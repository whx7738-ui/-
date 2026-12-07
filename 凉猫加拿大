# -*- coding: utf-8 -*-
"""
凉猫加拿大 PC28 高置信度预测
- 多开奖源自动切换（不再依赖 pc28.world 多期接口）
- GitHub 自动检查/下载更新
"""

import tkinter as tk
from tkinter import messagebox, scrolledtext
import requests
import threading
import time
import json
import os
import sys
import hashlib
from datetime import datetime

# ===================== 请修改这里 =====================
APP_VERSION = "1.2.0"   # 每次发布新功能就改这个版本号
# 你的 GitHub 仓库 raw 根目录（末尾必须有 /）
GITHUB_RAW_BASE = "https://raw.githubusercontent.com/whx7738-ui/-/refs/heads/main/%E5%87%89%E7%8C%AB%E5%8A%A0%E6%8B%BF%E5%A4%A7/"
# ====================================================

try:
    import winsound
    HAS_WINSOUND = True
except Exception:
    HAS_WINSOUND = False


class AutoPC28App:
    def __init__(self, root):
        self.root = root
        self.root.title(f"凉猫加拿大  v{APP_VERSION}")
        self.root.geometry("900x1020")
        self.root.configure(bg="#1e1e2e")
        self.root.resizable(False, False)

        self.bg = "#1e1e2e"
        self.card = "#2a2a3c"
        self.accent = "#7aa2f7"
        self.text = "#cdd6f4"
        self.success = "#a6e3a1"
        self.warning = "#f9e2af"
        self.danger = "#f38ba8"

        self.running = False
        self.last_nbr = None
        self.last_predict = None
        self.last_dual = None
        self.history = []
        self.history_file = "pc28_history.json"
        self.size_lose_streak = 0
        self.backtest_done = False
        self._lock = threading.Lock()
        self.local_buffer = []  # 本地缓存最近开奖，用于构建历史窗口

        self.load_history()
        self.setup_ui()
        self.root.protocol("WM_DELETE_WINDOW", self.on_close)

        # 启动时检查更新 + 回测 + 自动刷新
        threading.Thread(target=self.check_update_silent, daemon=True).start()
        self.start_backfill()
        self.start_auto()

    # ---------------- 历史读写 ----------------
    def load_history(self):
        if os.path.exists(self.history_file):
            try:
                with open(self.history_file, "r", encoding="utf-8") as f:
                    self.history = json.load(f)
            except Exception:
                self.history = []

    def save_history(self):
        try:
            with open(self.history_file, "w", encoding="utf-8") as f:
                json.dump(self.history[-400:], f, ensure_ascii=False, indent=2)
        except Exception:
            pass

    def play_sound(self, correct=None):
        try:
            if HAS_WINSOUND:
                if correct is True:
                    winsound.Beep(1200, 160)
                    time.sleep(0.04)
                    winsound.Beep(1500, 160)
                elif correct is False:
                    winsound.Beep(380, 280)
                else:
                    winsound.Beep(800, 110)
            else:
                print("\a")
        except Exception:
            pass

    # ---------------- UI ----------------
    def setup_ui(self):
        tk.Label(self.root, text="凉猫加拿大", font=("Microsoft YaHei", 17, "bold"),
                 bg=self.bg, fg=self.accent).pack(pady=(10, 2))
        tk.Label(self.root, text=f"v{APP_VERSION}  ·  凉猫",
                 font=("Microsoft YaHei", 9), bg=self.bg, fg="#a6adc8").pack(pady=(0, 8))

        status_frame = tk.Frame(self.root, bg=self.card, padx=12, pady=6)
        status_frame.pack(fill="x", padx=16, pady=3)
        self.status_label = tk.Label(status_frame, text="正在连接数据源...", font=("Microsoft YaHei", 10),
                                     bg=self.card, fg=self.warning)
        self.status_label.pack(side="left")
        self.time_label = tk.Label(status_frame, text="", font=("Consolas", 10),
                                   bg=self.card, fg="#a6adc8")
        self.time_label.pack(side="right")

        top_frame = tk.Frame(self.root, bg=self.card, padx=14, pady=8)
        top_frame.pack(fill="x", padx=16, pady=5)

        left = tk.Frame(top_frame, bg=self.card)
        left.pack(side="left", fill="both", expand=True)
        tk.Label(left, text="最新开奖", font=("Microsoft YaHei", 10, "bold"),
                 bg=self.card, fg=self.accent).pack(anchor="w")
        self.latest_info = tk.Label(left, text="等待数据...", font=("Microsoft YaHei", 12),
                                    bg=self.card, fg=self.text, justify="left")
        self.latest_info.pack(anchor="w", pady=3)

        right = tk.Frame(top_frame, bg=self.card)
        right.pack(side="right", padx=(10, 0))
        tk.Label(right, text="详细输赢统计（仅出手期）", font=("Microsoft YaHei", 10, "bold"),
                 bg=self.card, fg=self.accent).pack(anchor="e")
        self.acc_label = tk.Label(right, text="暂无数据", font=("Microsoft YaHei", 10),
                                  bg=self.card, fg=self.warning, justify="right")
        self.acc_label.pack(anchor="e")

        self.predict_label = tk.Label(self.root, text="【 单组：等待计算 】", font=("Microsoft YaHei", 20, "bold"),
                                      bg=self.bg, fg=self.warning)
        self.predict_label.pack(pady=(8, 2))

        self.dual_label = tk.Label(self.root, text="【 双组：等待计算 】", font=("Microsoft YaHei", 16, "bold"),
                                   bg=self.bg, fg=self.accent)
        self.dual_label.pack(pady=(0, 4))

        self.streak_record_label = tk.Label(
            self.root, text="组合连赢/连输：最高连赢 0 把 ｜ 最高连输 0 把 ｜ 当前连胜 0  连败 0",
            font=("Microsoft YaHei", 10, "bold"), bg=self.bg, fg=self.accent)
        self.streak_record_label.pack(pady=(0, 2))

        self.size_streak_label = tk.Label(
            self.root, text="大小连赢/连输：最高连赢 0 把 ｜ 最高连输 0 把 ｜ 当前连胜 0  连败 0",
            font=("Microsoft YaHei", 10, "bold"), bg=self.bg, fg=self.success)
        self.size_streak_label.pack(pady=(0, 2))

        self.confidence_label = tk.Label(self.root, text="", font=("Microsoft YaHei", 11),
                                         bg=self.bg, fg=self.accent)
        self.confidence_label.pack(pady=(0, 6))

        detail_frame = tk.Frame(self.root, bg=self.card, padx=12, pady=8)
        detail_frame.pack(fill="both", expand=True, padx=16, pady=4)
        tk.Label(detail_frame, text="趋势分析", font=("Microsoft YaHei", 10, "bold"),
                 bg=self.card, fg=self.accent).pack(anchor="w")
        self.detail_text = scrolledtext.ScrolledText(
            detail_frame, font=("Microsoft YaHei", 10), bg="#313244", fg=self.text,
            height=10, relief="flat", wrap="word"
        )
        self.detail_text.pack(fill="both", expand=True, pady=5)

        hist_frame = tk.Frame(self.root, bg=self.card, padx=12, pady=6)
        hist_frame.pack(fill="x", padx=16, pady=4)
        tk.Label(hist_frame, text="最近出手记录（最新在上）", font=("Microsoft YaHei", 9, "bold"),
                 bg=self.card, fg=self.accent).pack(anchor="w")
        self.hist_text = tk.Label(hist_frame, text="暂无记录", font=("Consolas", 9),
                                  bg=self.card, fg="#a6adc8", justify="left", anchor="w")
        self.hist_text.pack(anchor="w", fill="x")

        btn_frame = tk.Frame(self.root, bg=self.bg)
        btn_frame.pack(pady=8)
        tk.Button(btn_frame, text="立即刷新", font=("Microsoft YaHei", 10),
                  bg=self.accent, fg="#1e1e2e", relief="flat", padx=14, pady=5,
                  command=self.manual_refresh).pack(side="left", padx=5)
        self.auto_btn = tk.Button(btn_frame, text="停止自动", font=("Microsoft YaHei", 10),
                                  bg=self.danger, fg="white", relief="flat", padx=14, pady=5,
                                  command=self.toggle_auto)
        self.auto_btn.pack(side="left", padx=5)
        tk.Button(btn_frame, text="检查更新", font=("Microsoft YaHei", 10),
                  bg="#89b4fa", fg="#1e1e2e", relief="flat", padx=14, pady=5,
                  command=self.check_update_manual).pack(side="left", padx=5)
        tk.Button(btn_frame, text="清空历史", font=("Microsoft YaHei", 10),
                  bg="#45475a", fg=self.text, relief="flat", padx=14, pady=5,
                  command=self.clear_history).pack(side="left", padx=5)

    # ---------------- 多开奖源 ----------------
    def _normalize_item(self, raw):
        """统一成内部格式：nbr, time, sum, combo, odd, big"""
        try:
            nbr = str(raw.get("nbr") or raw.get("issue") or raw.get("qihao") or "")
            if not nbr or nbr.startswith("9000"):  # 过滤假数据
                return None

            # 时间和值
            t = raw.get("time") or ""
            date = raw.get("date") or ""
            if date and t and " " not in t:
                time_str = f"{date} {t}"
            else:
                time_str = t or raw.get("opentime") or ""

            # sum
            s = raw.get("sum") or raw.get("num") or raw.get("total")
            if s is None and raw.get("number"):
                parts = str(raw["number"]).replace("=", "+").split("+")
                s = sum(int(x) for x in parts[:3] if x.strip().isdigit())
            s = int(s)

            # combo
            combo = raw.get("combination") or raw.get("combo") or ""
            if not combo:
                size = "大" if s >= 14 else "小"
                parity = "单" if s % 2 == 1 else "双"
                combo = size + parity

            odd = combo.endswith("单") or (s % 2 == 1)
            big = combo.startswith("大") or (s >= 14)

            return {
                "nbr": nbr,
                "time": time_str,
                "sum": s,
                "combo": combo,
                "odd": odd,
                "big": big,
            }
        except Exception:
            return None

    def fetch_from_pc28help(self, limit=30):
        url = f"https://pc28.help/api/kj.json?nbr={limit}"
        resp = requests.get(url, timeout=6)
        data = resp.json()
        rows = data.get("data") or []
        items = []
        for r in rows:
            it = self._normalize_item(r)
            if it:
                items.append(it)
        return items if items else None

    def fetch_from_kjpc28im(self, limit=30):
        url = f"https://kj.pc28.im/api/kj.json?nbr={limit}"
        resp = requests.get(url, timeout=8)
        data = resp.json()
        rows = data.get("data") or []
        items = []
        for r in rows:
            it = self._normalize_item(r)
            if it:
                items.append(it)
        return items if items else None

    def fetch_from_pc28world_latest(self):
        """仅最新一期（免Key）"""
        url = "https://pc28.world/api/v1/draws/latest"
        resp = requests.get(url, timeout=5)
        data = resp.json()
        if not data.get("ok"):
            return None
        d = data.get("data", {}).get("draw") or {}
        it = self._normalize_item({
            "nbr": d.get("nbr"),
            "time": d.get("time"),
            "sum": d.get("sum"),
            "combo": d.get("combo"),
            "number": f"{d.get('n1')}+{d.get('n2')}+{d.get('n3')}",
        })
        return [it] if it else None

    def fetch_data(self, limit=30):
        """多源尝试，返回『最新在前』的列表"""
        sources = [
            ("pc28.help", lambda: self.fetch_from_pc28help(limit)),
            ("kj.pc28.im", lambda: self.fetch_from_kjpc28im(limit)),
            ("pc28.world(latest)", self.fetch_from_pc28world_latest),
        ]
        last_err = None
        for name, fn in sources:
            try:
                items = fn()
                if items and len(items) >= 1:
                    # 合并进本地缓冲
                    self._merge_buffer(items)
                    # 优先返回缓冲里足够长的历史
                    if len(self.local_buffer) >= min(10, limit):
                        return self.local_buffer[:limit]
                    return items
            except Exception as e:
                last_err = e
                continue
        return None

    def _merge_buffer(self, items):
        """把新数据合并进本地缓冲，按期号去重，最新在前"""
        by_nbr = {str(x["nbr"]): x for x in self.local_buffer}
        for it in items:
            by_nbr[str(it["nbr"])] = it
        merged = sorted(by_nbr.values(), key=lambda x: int(x["nbr"]), reverse=True)
        self.local_buffer = merged[:200]

    # ---------------- 核心预测 ----------------
    def get_dual_group(self, single):
        mapping = {
            "大单": "大单 + 小双",
            "大双": "大双 + 小单",
            "小单": "小单 + 大双",
            "小双": "小双 + 大单",
        }
        return mapping.get(single, "—")

    def _core_predict(self, window, size_lose_streak=0):
        if len(window) < 10:
            return None
        S1, S2, S3 = window[0]["sum"], window[1]["sum"], window[2]["sum"]
        T = 0.5 * S1 + 0.3 * S2 + 0.2 * S3
        size = "大" if T >= 13.5 else "小"

        force_reverse = False
        if size_lose_streak >= 3:
            size = "小" if size == "大" else "大"
            force_reverse = True

        odd_count = sum(1 for i in window[:10] if i["odd"])
        even_count = 10 - odd_count
        if odd_count > 5.5:
            parity = "双"
        elif even_count > 5.5:
            parity = "单"
        else:
            last = "单" if window[0]["odd"] else "双"
            parity = "双" if last == "单" else "单"

        predict = size + parity
        omit = {"大单": 0, "大双": 0, "小单": 0, "小双": 0}
        for item in window:
            combo = item["combo"]
            for k in omit:
                if k == combo:
                    break
                omit[k] += 1

        high_confidence = False
        reason = []
        if abs(T - 13.5) >= 1.8:
            high_confidence = True
            reason.append(f"趋势偏离较大(|T-13.5|={abs(T - 13.5):.1f})")
        if omit[predict] >= 6:
            high_confidence = True
            reason.append(f"组合遗漏{omit[predict]}期")
        if force_reverse:
            high_confidence = True
            reason.append("已触发连错反转")

        r = (S1 + S2 + S3) % 3
        r_note = {0: "余0→优先小", 1: "余1→优先大", 2: "余2→正常"}[r]

        return {
            "T": round(T, 2),
            "size": size,
            "parity": parity,
            "predict": predict,
            "dual": self.get_dual_group(predict),
            "omit": omit,
            "r": r,
            "r_note": r_note,
            "odd_count": odd_count,
            "even_count": even_count,
            "force_reverse": force_reverse,
            "high_confidence": high_confidence,
            "reason": " | ".join(reason) if reason else "条件不足",
        }

    def calculate(self, items):
        if len(items) < 10:
            return None
        core = self._core_predict(items, self.size_lose_streak)
        if not core:
            return None
        result = {
            "nbr": items[0]["nbr"],
            "time": items[0]["time"],
            "sum": items[0]["sum"],
            "combo": items[0]["combo"],
        }
        result.update(core)
        return result

    # ---------------- 回测补足 100 把 ----------------
    def start_backfill(self):
        threading.Thread(target=self.backfill_task, daemon=True).start()

    def backfill_task(self):
        items = self.fetch_data(130)
        if not items or len(items) < 20:
            self.backtest_done = True
            return
        try:
            added = self.backfill_history(items, target=100)
        except Exception:
            added = 0
        self.backtest_done = True
        if added:
            try:
                self.root.after(0, self.update_accuracy)
            except Exception:
                pass

    def backfill_history(self, items, target=100):
        with self._lock:
            existing = {h["nbr"] for h in self.history}
            existing_count = len([h for h in self.history if h.get("bet", True)])
            need = target - existing_count
            if need <= 0:
                return 0
            max_i = min(len(items) - 11, need)
            if max_i <= 0:
                return 0
            records = []
            size_lose = 0
            for i in range(max_i, 0, -1):
                window = items[i + 1: i + 11]
                if len(window) < 10:
                    continue
                core = self._core_predict(window, size_lose)
                if not core:
                    continue
                nbr = items[i]["nbr"]
                if nbr in existing:
                    continue
                actual = items[i]["combo"]
                size_correct = (core["predict"][0] == actual[0])
                size_lose = 0 if size_correct else size_lose + 1
                dual = core["dual"]
                dual_correct = actual in dual.split(" + ")
                records.append({
                    "nbr": nbr,
                    "predict": core["predict"],
                    "actual": actual,
                    "combo_correct": core["predict"] == actual,
                    "dual": dual,
                    "dual_correct": dual_correct,
                    "size_correct": size_correct,
                    "parity_correct": core["predict"][1] == actual[1],
                    "bet": True,
                    "backtest": True,
                })
            if records:
                new_nbrs = {r["nbr"] for r in records}
                self.history = records + [h for h in self.history if h["nbr"] not in new_nbrs]
                self.save_history()
            return len(records)

    # ---------------- 统计 ----------------
    def update_accuracy(self):
        with self._lock:
            bet_history = [h for h in self.history if h.get("bet", True)]

        if not bet_history:
            self.acc_label.config(text="暂无出手记录", fg=self.warning)
            self.streak_record_label.config(
                text="组合连赢/连输：最高连赢 0 把 ｜ 最高连输 0 把 ｜ 当前连胜 0  连败 0")
            self.size_streak_label.config(
                text="大小连赢/连输：最高连赢 0 把 ｜ 最高连输 0 把 ｜ 当前连胜 0  连败 0")
            self.hist_text.config(text="暂无记录")
            return

        da_win = da_lose = xiao_win = xiao_lose = 0
        dan_win = dan_lose = shuang_win = shuang_lose = 0
        combo_correct = dual_win = dual_lose = 0
        best_win = best_lose = cur_win = cur_lose = 0
        size_best_win = size_best_lose = size_cur_win = size_cur_lose = 0

        for h in bet_history:
            pred, actual = h["predict"], h["actual"]
            if h.get("combo_correct"):
                combo_correct += 1
                cur_win += 1
                cur_lose = 0
            else:
                cur_lose += 1
                cur_win = 0
            best_win = max(best_win, cur_win)
            best_lose = max(best_lose, cur_lose)

            size_ok = h.get("size_correct")
            if size_ok is None:
                size_ok = (pred[0] == actual[0])
            if size_ok:
                size_cur_win += 1
                size_cur_lose = 0
            else:
                size_cur_lose += 1
                size_cur_win = 0
            size_best_win = max(size_best_win, size_cur_win)
            size_best_lose = max(size_best_lose, size_cur_lose)

            dual = h.get("dual") or self.get_dual_group(pred)
            dual_ok = h.get("dual_correct")
            if dual_ok is None:
                dual_ok = actual in dual.split(" + ")
            if dual_ok:
                dual_win += 1
            else:
                dual_lose += 1

            if pred[0] == "大":
                da_win += 1 if actual[0] == "大" else 0
                da_lose += 0 if actual[0] == "大" else 1
            else:
                xiao_win += 1 if actual[0] == "小" else 0
                xiao_lose += 0 if actual[0] == "小" else 1
            if pred[1] == "单":
                dan_win += 1 if actual[1] == "单" else 0
                dan_lose += 0 if actual[1] == "单" else 1
            else:
                shuang_win += 1 if actual[1] == "双" else 0
                shuang_lose += 0 if actual[1] == "双" else 1

        total = len(bet_history)
        combo_rate = combo_correct / total * 100 if total else 0
        dual_total = dual_win + dual_lose
        dual_rate = dual_win / dual_total * 100 if dual_total else 0

        text = (
            f"累计出手：第 {total} 把\n"
            f"组合正确：{combo_correct}/{total} ({combo_rate:.1f}%)\n"
            f"双组累积：赢{dual_win}  输{dual_lose} ({dual_rate:.1f}%)\n"
            f"大：赢{da_win}  输{da_lose}\n"
            f"小：赢{xiao_win}  输{xiao_lose}\n"
            f"单：赢{dan_win}  输{dan_lose}\n"
            f"双：赢{shuang_win}  输{shuang_lose}"
        )
        color = self.success if combo_rate >= 55 else (self.warning if combo_rate >= 48 else self.danger)
        self.acc_label.config(text=text, fg=color)

        self.streak_record_label.config(
            text=f"组合连赢/连输：最高连赢 {best_win} 把 ｜ 最高连输 {best_lose} 把 ｜ 当前连胜 {cur_win}  连败 {cur_lose}")
        self.size_streak_label.config(
            text=f"大小连赢/连输：最高连赢 {size_best_win} 把 ｜ 最高连输 {size_best_lose} 把 ｜ 当前连胜 {size_cur_win}  连败 {size_cur_lose}")

        lines = []
        for h in reversed(bet_history[-7:]):
            mark = "✓" if h.get("combo_correct") else "✗"
            dual_ok = h.get("dual_correct")
            if dual_ok is None:
                dual_ok = h["actual"] in self.get_dual_group(h["predict"]).split(" + ")
            dual_mark = "✓" if dual_ok else "✗"
            lines.append(f"{h['nbr']} 预:{h['predict']} 实:{h['actual']} {mark}  双组{dual_mark}")
        self.hist_text.config(text="\n".join(lines) if lines else "暂无记录")

    def update_ui(self, result, is_new_draw=False):
        if not result:
            self.status_label.config(text="数据获取失败，重试中...", fg=self.danger)
            return
        self.latest_info.config(
            text=f"第 {result['nbr']} 期   {result['time']}\n开奖：{result['sum']}   形态：{result['combo']}")
        if result["high_confidence"]:
            self.predict_label.config(text=f"【 单组：{result['predict']} 】", fg=self.success)
            self.dual_label.config(text=f"【 双组：{result['dual']} 】", fg=self.accent)
            self.confidence_label.config(text=f"高置信度出手 ｜ {result['reason']}", fg=self.success)
        else:
            self.predict_label.config(text="【 单组：观望 】", fg=self.warning)
            self.dual_label.config(text="【 双组：观望 】", fg=self.warning)
            self.confidence_label.config(text=f"置信度不足 ｜ {result['reason']}", fg=self.warning)

        reverse_note = "\n【已触发连错反转保护】" if result.get("force_reverse") else ""
        detail = f"""趋势分 T = {result['T']}
大小倾向：{result['size']}{reverse_note}
单双倾向：{result['parity']}
"""
        self.detail_text.delete(1.0, tk.END)
        self.detail_text.insert(tk.END, detail)
        self.status_label.config(text=f"数据正常 · 期号 {result['nbr']}", fg=self.success)
        self.time_label.config(text=datetime.now().strftime("%H:%M:%S"))
        self.update_accuracy()
        if is_new_draw:
            self.play_sound()

    def check_previous(self, current_items):
        if self.last_predict is None or self.last_nbr is None:
            return
        for item in current_items:
            if str(item["nbr"]) == str(self.last_nbr):
                actual = item["combo"]
                if self.last_predict != "观望":
                    combo_correct = (self.last_predict == actual)
                    size_correct = (self.last_predict[0] == actual[0])
                    parity_correct = (self.last_predict[1] == actual[1])
                    dual = self.last_dual or self.get_dual_group(self.last_predict)
                    dual_correct = actual in dual.split(" + ")
                    self.size_lose_streak = 0 if size_correct else self.size_lose_streak + 1
                    with self._lock:
                        if not any(str(h["nbr"]) == str(self.last_nbr) for h in self.history):
                            self.history.append({
                                "nbr": self.last_nbr,
                                "predict": self.last_predict,
                                "actual": actual,
                                "combo_correct": combo_correct,
                                "dual": dual,
                                "dual_correct": dual_correct,
                                "size_correct": size_correct,
                                "parity_correct": parity_correct,
                                "bet": True,
                            })
                            self.save_history()
                            self.play_sound(correct=combo_correct)
                break

    def auto_loop(self):
        while self.running:
            items = self.fetch_data(30)
            if items:
                current_nbr = items[0]["nbr"]
                is_new = (self.last_nbr is None) or (str(current_nbr) != str(self.last_nbr))
                if is_new:
                    self.check_previous(items)
                    result = self.calculate(items)
                    if result:
                        if result["high_confidence"]:
                            self.last_predict = result["predict"]
                            self.last_dual = result["dual"]
                        else:
                            self.last_predict = "观望"
                            self.last_dual = None
                        self.last_nbr = result["nbr"]
                        try:
                            self.root.after(0, self.update_ui, result, True)
                        except Exception:
                            pass
                else:
                    try:
                        self.root.after(0, lambda: self.time_label.config(
                            text=datetime.now().strftime("%H:%M:%S")))
                    except Exception:
                        pass
            else:
                try:
                    self.root.after(0, lambda: self.status_label.config(
                        text="网络异常，正在切换备用源...", fg=self.danger))
                except Exception:
                    pass
            time.sleep(2.8)

    def start_auto(self):
        self.running = True
        threading.Thread(target=self.auto_loop, daemon=True).start()

    def toggle_auto(self):
        if self.running:
            self.running = False
            self.auto_btn.config(text="开启自动", bg=self.success)
            self.status_label.config(text="已停止自动刷新", fg=self.warning)
        else:
            self.running = True
            self.auto_btn.config(text="停止自动", bg=self.danger)
            threading.Thread(target=self.auto_loop, daemon=True).start()

    def manual_refresh(self):
        items = self.fetch_data(30)
        if items:
            self.check_previous(items)
            result = self.calculate(items)
            if result:
                if result["high_confidence"]:
                    self.last_predict = result["predict"]
                    self.last_dual = result["dual"]
                else:
                    self.last_predict = "观望"
                    self.last_dual = None
                self.last_nbr = result["nbr"]
                self.update_ui(result, is_new_draw=True)
        else:
            messagebox.showwarning("提示", "所有开奖源暂时无法访问，请稍后重试")

    def clear_history(self):
        if messagebox.askyesno("确认", "确定要清空所有历史记录吗？"):
            with self._lock:
                self.history = []
                self.size_lose_streak = 0
                self.save_history()
            self.update_accuracy()
            self.hist_text.config(text="暂无记录")

    # ---------------- GitHub 自动更新 ----------------
    def check_update_silent(self):
        try:
            self._do_check_update(silent=True)
        except Exception:
            pass

    def check_update_manual(self):
        threading.Thread(target=lambda: self._do_check_update(silent=False), daemon=True).start()

    def _do_check_update(self, silent=True):
        if "你的用户名" in GITHUB_RAW_BASE:
            if not silent:
                messagebox.showinfo("提示", "请先在代码里把 GITHUB_RAW_BASE 改成你自己的仓库地址")
            return
        try:
            ver_url = GITHUB_RAW_BASE + "version.txt"
            r = requests.get(ver_url, timeout=8)
            if r.status_code != 200:
                if not silent:
                    messagebox.showwarning("更新", "无法获取远程版本信息")
                return
            remote_ver = r.text.strip()
            if remote_ver == APP_VERSION:
                if not silent:
                    messagebox.showinfo("更新", f"已是最新版本 v{APP_VERSION}")
                return

            if silent:
                # 静默有更新时弹一次
                def ask():
                    if messagebox.askyesno("发现新版本", f"远程版本：{remote_ver}\n当前版本：{APP_VERSION}\n\n是否立即更新并重启？"):
                        self._download_and_restart(remote_ver)
                self.root.after(0, ask)
            else:
                if messagebox.askyesno("发现新版本", f"远程版本：{remote_ver}\n当前版本：{APP_VERSION}\n\n是否立即更新并重启？"):
                    self._download_and_restart(remote_ver)
        except Exception as e:
            if not silent:
                messagebox.showerror("更新失败", str(e))

    def _download_and_restart(self, remote_ver):
        try:
            py_url = GITHUB_RAW_BASE + "pc28_app.py"
            r = requests.get(py_url, timeout=15)
            if r.status_code != 200:
                messagebox.showerror("更新失败", "下载主程序失败")
                return
            # 写到当前脚本同目录
            script_path = os.path.abspath(sys.argv[0])
            bak_path = script_path + ".bak"
            try:
                if os.path.exists(script_path):
                    os.replace(script_path, bak_path)
            except Exception:
                pass
            with open(script_path, "w", encoding="utf-8") as f:
                f.write(r.text)
            messagebox.showinfo("更新成功", f"已更新到 v{remote_ver}，程序即将重启")
            self.running = False
            self.root.destroy()
            os.execv(sys.executable, [sys.executable, script_path])
        except Exception as e:
            messagebox.showerror("更新失败", str(e))

    def on_close(self):
        try:
            self.running = False
        except Exception:
            pass
        # 退出自动清空历史
        try:
            with self._lock:
                self.history = []
            if os.path.exists(self.history_file):
                os.remove(self.history_file)
        except Exception:
            pass
        try:
            self.root.destroy()
        except Exception:
            pass


if __name__ == "__main__":
    root = tk.Tk()
    app = AutoPC28App(root)
    root.mainloop()
