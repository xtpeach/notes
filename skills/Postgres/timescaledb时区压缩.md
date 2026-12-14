---
title: timescaledb时区压缩
notebook: 专业技能
section: Postgres
source: OneNote 本地全文索引导出
---

# timescaledb时区压缩

timescaledb时区压缩

SELECT drop_chunks(INTERVAL '5 days', 'd_state_model_structure_score_his');

SELECT drop_chunks(INTERVAL '5 days', 'd_state_model_structure_score_object_metric_his');

SELECT drop_chunks(INTERVAL '5 days', 'd_state_model_structure_score_object_type_his');

SELECT drop_chunks(INTERVAL '5 days', 'd_state_model_target_score_his');

SELECT drop_chunks(INTERVAL '5 days', 'd_state_model_target_score_item_his');

SELECT drop_chunks(INTERVAL '5 days', 'd_state_model_target_score_metric_his');

SELECT drop_chunks(INTERVAL '5 days', 'mon_indexdata_his');

SELECT drop_chunks(INTERVAL '5 days', 'mon_warn_log_his');
