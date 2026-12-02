# Awad 2016 的 6 個 SNDlib 拓樸：Gurobi 快照實驗（2026-12-03）

## ⚠ 2026-12-03 更新：改成只跑 10 條流量，6 個拓樸平行跑

原本的 360 題太久了，長條圖只需要 10 條流量，每個拓樸 10 題，共 60 題。

1. **先停掉**正在跑的指令（按 Ctrl+C）。`results_awad/` 裡已經寫出的 CSV 留著，不用刪。
2. `git pull` 拿到新的 seed 檔：`seed_awad_<拓樸>_nf10.json`。
   - batch_id 是 21～30，和原本 360 題版的編號相同，batch 裡也有 `nf`、`run`。
3. 在 `milp_transfer/` 底下用 PowerShell 執行下面這行，會開 6 個視窗同時跑：

```
foreach ($t in 'pdh','diyuan','dfngwin','newyork','ta1','india35') { Start-Process python -ArgumentList "milp_energy_saving.py --topo awad_$t --seed-path seed_awad_${t}_nf10.json --all-batches --time-limit 60 --csv-out results_awad/awad_${t}_nf10_results.csv --paths-out results_awad/awad_${t}_nf10_paths.jsonl" }
```

- 預估時間：最慢的是 11 節點的小拓樸，最壞 10 題 × 60 秒，所以大約 10～15 分鐘。6 個視窗同時跑，Gurobi 會互相搶 CPU，可能再慢一點。
- 6 個視窗都關掉，就表示跑完了。
- 跑完後照最後一段 push 回來。`*_nf10_*` 和舊的部分結果都要一起 push。

---

以下是原本的 360 題版本，留作紀錄，**不用再跑**。

## 這批實驗要做什麼

這批要算的是 `ESP論文研究/notes/Q1_圖表/圖組_ESP` 那組圖缺的 MILP 最佳解，當作圖上的天花板。

- **流量**：和 heuristic（`esp_lowflow_raw.py`）是同一批，用 `random.Random(run)` 抽，U[50, 200] Mbps。
- **能耗**：switch 146 W、link 0.18 W，容量 10000 Mbps。
- **節點對應**：host:switch 是 1:1，`h{n}` 就是 dpid n，`host_to_switch` 不用改。
- **各拓樸的規模**：每個拓樸 60 題，也就是流量數 3／5／10／15／20／30 × 10 次。
  - batch_id 1～10 是 3 條流量、11～20 是 5 條，依此類推。
  - seed 的 batch 裡另外記了 `nf`、`run`，可以直接對回 heuristic 的結果。

| `--topo` | 節點數 N | link 數 L | seed |
|---|---|---|---|
| awad_ta1 | 24 | 51 | seed_awad_ta1.json |
| awad_india35 | 35 | 80 | seed_awad_india35.json |
| awad_pdh | 11 | 34 | seed_awad_pdh.json |
| awad_newyork | 16 | 49 | seed_awad_newyork.json |
| awad_diyuan | 11 | 42 | seed_awad_diyuan.json |
| awad_dfngwin | 11 | 47 | seed_awad_dfngwin.json |

- 節點名稱對照放在 `awad_node_map.json`。
- 參數沿用之前的實驗：`--time-limit 60`，不設 `--mip-gap`。
- 會另外輸出 `--paths-out`，用來算開了幾台 switch 和路徑長度。

## 執行（在 `milp_transfer/` 底下）

```
mkdir results_awad
python milp_energy_saving.py --topo awad_pdh --seed-path seed_awad_pdh.json --all-batches --time-limit 60 --csv-out results_awad/awad_pdh_results.csv --paths-out results_awad/awad_pdh_paths.jsonl
python milp_energy_saving.py --topo awad_diyuan --seed-path seed_awad_diyuan.json --all-batches --time-limit 60 --csv-out results_awad/awad_diyuan_results.csv --paths-out results_awad/awad_diyuan_paths.jsonl
python milp_energy_saving.py --topo awad_dfngwin --seed-path seed_awad_dfngwin.json --all-batches --time-limit 60 --csv-out results_awad/awad_dfngwin_results.csv --paths-out results_awad/awad_dfngwin_paths.jsonl
python milp_energy_saving.py --topo awad_newyork --seed-path seed_awad_newyork.json --all-batches --time-limit 60 --csv-out results_awad/awad_newyork_results.csv --paths-out results_awad/awad_newyork_paths.jsonl
python milp_energy_saving.py --topo awad_ta1 --seed-path seed_awad_ta1.json --all-batches --time-limit 60 --csv-out results_awad/awad_ta1_results.csv --paths-out results_awad/awad_ta1_paths.jsonl
python milp_energy_saving.py --topo awad_india35 --seed-path seed_awad_india35.json --all-batches --time-limit 60 --csv-out results_awad/awad_india35_results.csv --paths-out results_awad/awad_india35_paths.jsonl
```

- 預估時間：最壞的情況是 360 題 × 60 秒，大約 6 小時；Gurobi 應該會快很多。
- 本機的試算結果（用 scipy HiGHS，不是 Gurobi）：
  - PDH 10 條流量有 6／10 題卡在 60 秒；
  - India35 10 條流量每題 0.3～49 秒。
- 所以 `TIME_LIMIT(次佳解)` 的出現是預期中的。回來後會看 `mip_gap`，標明哪些題目不是證明過的最優解。

## 跑完之後

確認每個 csv 都有 60 列、`topo` 欄位正確，然後 commit 並 push 回來。`.gitignore` 擋掉了 `*.csv`，所以要加 `-f`：

```
git add -f results_awad/*.csv results_awad/*.jsonl
git commit -m "新增 Awad 6 拓樸 Gurobi 快照結果"
git push
```
