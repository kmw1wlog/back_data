# back_data transfer inventory

Generated: 2026-05-15 15:40:38 KST

## Summary
- Estimated selected transfer volume: 21.266 GB
- Dedicated 2-minute bar dataset: not found locally
- Main GitHub target: https://github.com/kmw1wlog/back_data.git
- Practical note: this volume is too large for normal Git blobs; Git LFS or zip/offline copy is the realistic path.

## Selected datasets

| group | dataset | category | date range | size (GB) | files | path |
|---|---|---|---|---:|---:|---|
| A | kospi_1m_parquet | price_1m | 2024-03-11 ~ 2026-04-02 | 2.394 | 123902 | `C:\Users\user\Downloads\cybos_test\output_parquet` |
| B | kosdaq_1m_parquet | price_1m | 2024-03-13 ~ 2026-04-03 | 1.367 | 66854 | `C:\Users\user\Downloads\cybos_test\output_parquet_kosdaq` |
| C | kospi_5m_parquet | price_5m | 2021-02-25 ~ 2026-04-03 | 0.911 | 43780 | `C:\Users\user\Downloads\cybos_test\output_parquet_5m` |
| D | kosdaq_5m_parquet | price_5m | 2021-02-26 ~ 2026-04-03 | 0.829 | 38821 | `C:\Users\user\Downloads\cybos_test\output_parquet_5m_kosdaq` |
| - | bar_2m | price_2m | not found | 0 | 0 | `` |
| E | kosdaq_daily_wrds | price_daily | 1984-01-02 ~ 2026-04-02 | 0.352 | 1019 | `C:\Users\user\Downloads\cybos_test\daily_kosdaq` |
| F | stock_investor_intraday | realtime_3broker | 2026-04-17 ~ 2026-05-13 | 0.01 | 759 | `C:\Users\user\Downloads\cybos_test\cybos_platform_v2\data\raw\stock_investor_intraday` |
| G | program_intraday | realtime_3broker | 2026-04-17 ~ 2026-05-13 | 0.16 | 895 | `C:\Users\user\Downloads\cybos_test\cybos_platform_v2\data\raw\program_intraday` |
| H | kis_realtime_nonprice | realtime_3broker | 2026-04-21 ~ 2026-05-15 | 4.571 | 54649 | `C:\Users\user\Downloads\cybos_test\cybos_platform_v2\data\raw\kis_realtime_nonprice` |
| I | kiwoom_realtime_nonprice | realtime_3broker | 2026-04-22 ~ 2026-05-15 | 7.51 | 8983 | `C:\Users\user\Downloads\cybos_test\cybos_platform_v2\data\raw\kiwoom_realtime_nonprice` |
| J | investor_flow_raw | historical_nonprice | 2025-04-07 ~ 2026-04-06 | 0.088 | 4 | `C:\Users\user\Downloads\cybos_test\cybos_platform_v2\data\raw\investor_flow` |
| J | program_flow_raw | historical_nonprice | 2025-10-10 ~ 2026-04-07 | 0.028 | 3 | `C:\Users\user\Downloads\cybos_test\cybos_platform_v2\data\raw\program_flow` |
| J | investor_flow_curated | historical_nonprice | 2025-04-07 ~ 2026-04-06 | 0.088 | 4 | `C:\Users\user\Downloads\cybos_test\cybos_platform_v2\data\curated\investor_flow` |
| J | program_flow_curated | historical_nonprice | 2025-10-10 ~ 2026-04-07 | 0.028 | 3 | `C:\Users\user\Downloads\cybos_test\cybos_platform_v2\data\curated\program_flow` |
| K | krx_receipt_bundle | historical_event | 2024-04-01 ~ 2026-04-07 | 0.033 | 6 | `C:\Users\user\Downloads\cybos_test\krx_rceipt` |
| K | receipt_time_bundle | historical_event | 2024-04-01 ~ 2026-04-02 | 0.054 | 455 | `C:\Users\user\Downloads\cybos_test\receipt_time` |
| L | receipt_time_fullqueue_handoff | historical_event | 2014-11-14 ~ 2026-04-03 | 1.626 | 12257 | `C:\Users\user\Downloads\cybos_test\receipt_time_kosdaq_fullqueue_handoff_20260404` |
| M | opendart_split1 | historical_event | 2000-03-03 ~ 2026-04-03 | 0.766 | 39043 | `C:\Users\user\Downloads\cybos_test\opendart_kosdaq_fullhistory_split_1_by_corp` |
| N | opendart_split2 | historical_event | 2000-03-10 ~ 2026-04-03 | 0.451 | 22199 | `C:\Users\user\Downloads\cybos_test\opendart_kosdaq_fullhistory_split_2_by_corp` |

## Zip plan

| zip | group | size (GB) | note |
|---|---|---:|---|
| A_kospi_1m_parquet.zip | A | 2.394 | 1분봉 KOSPI |
| B_kosdaq_1m_parquet.zip | B | 1.367 | 1분봉 KOSDAQ |
| C_kospi_5m_parquet.zip | C | 0.911 | 5분봉 KOSPI |
| D_kosdaq_5m_parquet.zip | D | 0.829 | 5분봉 KOSDAQ |
| E_kosdaq_daily_wrds.zip | E | 0.352 | 일봉 KOSDAQ |
| F_daishin_stock_investor_intraday.zip | F | 0.01 | 대신 투자자 intraday |
| G_daishin_program_intraday.zip | G | 0.16 | 대신 프로그램 intraday |
| H_kis_realtime_nonprice.zip | H | 4.571 | KIS raw 전체 |
| I_kiwoom_realtime_nonprice.zip | I | 7.51 | 키움 raw 전체 |
| J_historical_flow_bundle.zip | J | 0.232 | 수급 히스토리컬 묶음 |
| K_receipt_bundle.zip | K | 0.087 | receipt 계열 소형 묶음 |
| L_receipt_time_fullqueue.zip | L | 1.626 | 대형 receipt_time handoff |
| M_opendart_split1.zip | M | 0.766 | OpenDART split1 |
| N_opendart_split2.zip | N | 0.451 | OpenDART split2 |

## Push status
- Repo clone succeeded.
- Actual raw dataset push is not attempted as a normal Git commit because multiple datasets exceed practical GitHub Git blob usage and total volume is about 21.266 GB.
- Metadata/manifests are ready for repository push.
