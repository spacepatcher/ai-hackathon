<table>
<thead>
<tr>
<th>Этап</th>
<th>Вход</th>
<th>Действия над данными</th>
<th>Выход</th>
<th>Рекомендуемый стек</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>1. Source systems</code></td>
<td>Cloud, K8s, SCM, IdP, ITSM, MDM, NetBox, SaaS</td>
<td>Чтение API, получение webhook, выгрузка snapshot</td>
<td>Raw records/events</td>
<td>Нативные API, OAuth2, service accounts</td>
</tr>
<tr>
<td><code>2. Collectors / Connectors</code></td>
<td>Сырые ответы API и события</td>
<td><code>extract</code>, <code>checkpoint</code>, <code>retry</code>, <code>rate-limit handling</code>, добавление <code>source_system</code>, <code>external_id</code>, <code>collected_at</code></td>
<td>Технически обогащённые raw payloads</td>
<td><code>CloudQuery</code>, <code>Go</code>, <code>Python</code>, webhook receiver на <code>Go</code> / <code>FastAPI</code></td>
</tr>
<tr>
<td><code>3. Event bus</code></td>
<td>Webhooks и события изменений</td>
<td>Буферизация, асинхронная доставка, replay</td>
<td>Event stream</td>
<td><code>Kafka</code> или <code>Redpanda</code></td>
</tr>
<tr>
<td><code>4. Raw landing zone</code></td>
<td>Payloads из коннекторов и event bus</td>
<td><code>persist as-is</code>, versioning, partitioning, retention, replay support</td>
<td>Исторический raw слой</td>
<td><code>S3</code> / <code>GCS</code> / <code>MinIO</code>, <code>JSON</code>, <code>Parquet</code></td>
</tr>
<tr>
<td><code>5. Staging</code></td>
<td>Raw JSON/Parquet</td>
<td><code>parse</code>, <code>validate</code>, <code>flatten</code>, нормализация типов, выделение ключевых атрибутов</td>
<td>Staging tables</td>
<td><code>PostgreSQL</code></td>
</tr>
<tr>
<td><code>6. Normalization</code></td>
<td>Staging records из разных систем</td>
<td>Маппинг схем, унификация enum/value formats, маскирование чувствительных полей</td>
<td>Normalized asset candidates</td>
<td><code>dbt</code>, <code>Python</code>, <code>Go</code>, <code>Pydantic</code>, <code>JSON Schema</code></td>
</tr>
<tr>
<td><code>7. Identity resolution</code></td>
<td>Normalized candidates</td>
<td><code>match</code>, <code>dedupe</code>, определение canonical identity, конфликтный анализ</td>
<td>Matched groups / candidate merges</td>
<td><code>PostgreSQL</code>, <code>Redis</code></td>
</tr>
<tr>
<td><code>8. Reconciliation</code></td>
<td>Совпавшие объекты из нескольких источников</td>
<td><code>merge</code>, source precedence, confidence scoring, owner resolution, stale/orphan detection</td>
<td>Канонические сущности и связи</td>
<td><code>PostgreSQL</code>, rules в <code>YAML</code>, optional <code>OPA</code></td>
</tr>
<tr>
<td><code>9. Canonical inventory store</code></td>
<td>Reconciled entities/relations</td>
<td><code>upsert</code>, history tracking, soft delete/tombstone, freshness update, provenance attach</td>
<td>Рабочая inventory-модель</td>
<td><code>PostgreSQL</code></td>
</tr>
<tr>
<td><code>10. Search projection</code></td>
<td>Канонические сущности</td>
<td>Денормализация для поиска, индексация, фасеты, autocomplete</td>
<td>Search index</td>
<td><code>OpenSearch</code></td>
</tr>
<tr>
<td><code>11. Graph projection</code></td>
<td>Канонические связи</td>
<td>Построение графа зависимостей, traversal-оптимизация</td>
<td>Graph view</td>
<td><code>Neo4j</code> опционально</td>
</tr>
<tr>
<td><code>12. Analytics projection</code></td>
<td>Канонические и исторические данные</td>
<td>Snapshotting, агрегации, joins с security/cost/compliance данными</td>
<td>BI / reporting datasets</td>
<td><code>BigQuery</code>, <code>Snowflake</code>, <code>ClickHouse</code></td>
</tr>
<tr>
<td><code>13. API layer</code></td>
<td>Canonical DB, search, graph, analytics</td>
<td>Query serving, authz, filtering, pagination, quality annotation</td>
<td>REST / GraphQL API</td>
<td><code>Go</code> или <code>Node.js</code></td>
</tr>
<tr>
<td><code>14. UI / Portal</code></td>
<td>API responses</td>
<td>Поиск, карточки ассетов, связи, ownership, quality indicators</td>
<td>User-facing inventory portal</td>
<td><code>React</code>, <code>Backstage</code> plugin</td>
</tr>
<tr>
<td><code>15. Governance / Stewardship</code></td>
<td>Quality gaps, orphaned assets, conflicts</td>
<td>Review, remediation, owner assignment, exception handling</td>
<td>Исправленные данные и workflow signals</td>
<td>Custom UI, <code>Backstage</code>, ticket integration с <code>Jira</code> / <code>ServiceNow</code></td>
</tr>
</tbody>
</table>
