# Testes — glue_details

## O que é testado

`main()` (`app/glue_details/main.py`) e as funções de `app/glue_details/src/utils.py`: coleta paralela de detalhes e watch providers do TMDB, extração dos campos, tradução pt-BR, remoção de títulos que sumiram do TMDB, repair de duplicatas, modo changes e escrita na SOT. Athena, Secrets Manager, API TMDB e S3 são mockados.

## Estrutura

```
test/glue_details/
├── conftest.py               # sys.path de app/glue_details/ e stubs de awsglue/awsglue.utils
├── requirements_tests.txt
├── test_main.py              # main()
└── test_utils.py             # funções utilitárias
```

O `conftest.py` não define fixtures. Os testes usam `patch.object` inline e helpers locais de `test_utils.py` (`_BASE`, `_mock_movie_response`, `_mock_tv_response`) para montar respostas da API.

## Cobertura por área — `test_main.py`

| Classe | Comportamentos cobertos |
|---|---|
| `TestMain` | Chave do TMDB lida do Secrets Manager uma vez; IDs do discover da tabela certa por `media_type`; coleta de details e watch providers com os argumentos corretos e **pulada** quando o discover não traz IDs; Data Quality acionado **uma única vez** com as duas tabelas em `TABLE_NAME` e o `YEAR` da unidade; repairs (discover → watch providers → details) só quando `year == end_year`; log de uso do LLM ao final |
| `TestChangesMode` | Com `CHANGES_S3_PATH`, o fluxo `YEAR`/`END_YEAR` não roda; `process_changed_ids` recebe IDs, tabelas e janela de datas; DQ **uma vez por tabela** com todos os anos agrupados em `YEAR`, e nenhum DQ sem anos afetados; nunca chama `repair_discover_duplicates` |

## Cobertura por área — `test_utils.py`

| Área | Classes | Comportamentos e bordas |
|---|---|---|
| Extratores de campos | `TestExtract*` (elenco, diretor, roteiristas, compositor, produtores, fotografia, montagem, keywords, certificação BR, estreia teatral BR, trailer, produtoras, criadores, redes, países, idiomas, recomendados, similares, títulos alternativos) | Um mesmo conjunto de bordas por extrator: lista/dict vazio ou `None`, limite (top 5, top 3), formato movie × tv (`title`/`name`, `keywords`/`results`), deduplicação por nome, fallback (trailer não oficial). `TestExtractTrailerUrl` prefere o trailer oficial do YouTube |
| Séries | `TestExtractNextEpisodeToAir`, `TestExtractSeasons` | Próximo episódio ausente ou `None`; temporada futura sem `air_date`/`episode_count` **preserva o alinhamento posicional** entre as 4 colunas paralelas |
| Tradução | `TestExtractTranslationSlots`, `TestLabelLanguagesFromTmdb`, `TestAssignPtSource`, `TestAddTranslations{OverviewPt,KeywordsPt,TaglinePt,OrigemEIdioma}`, `TestCommonFieldsSlotEn` | Slot pt-BR do TMDB tem prioridade e nunca é sobrescrito; cache do S3 quando a fonte não mudou; LLM só no que falta; cópia direta quando a fonte já é `pt`; `original_language` não é critério; `*_needs_translation`, `*_pt_source` e o teto de tentativas; detecção nula mantém a linha |
| Modo changes | `TestForceReuseWhenUnflagged`, `TestFetchIdsFromChangesFile`, `TestFetchTmdbIdChanges`, `TestExtractTranslatableChanges`, `TestFetchTranslatableChangesForIds`, `TestResolveMatchedIdsForChangedIds`, `TestProcessChangedIds` | Reaproveitamento forçado só com idioma salvo `pt` (tradução falha não é forçada); paginação do `/changes` por ID só com `total_pages` confirmado; falha num ID não derruba o lote; IDs fora do discover descartados e registrados no S3; agrupamento por `year` da API; DQ por tabela |
| Retradução forçada | `TestAddTranslationsForceRetranslate` (parametrizado overview/keywords/tagline) | Ignora o cache mesmo com a fonte inalterada; restaura a tradução antiga quando o LLM devolve a fonte, mas **não** restaura texto de erro legado |
| Coleta e escrita | `TestCollectAndWriteDetails`, `TestCollectAndWriteWatchProviders`, `TestFetchTmdb*`, `TestParseWatchProviders`, `TestFetchCollectionsPtBr`, `TestRunDetailsAndWatchProvidersForYear` | Campos de série no DataFrame gravado; ID inválido ou com falha de API pulado sem propagar; merge com a partição existente; coleção deduplicada por id e falha de um ID não derruba os demais; `dq_job_name=None` não dispara DQ; `refresh_existing_ids` re-busca discover ∪ existentes |
| Remoção e poda | `TestRemoveNotFoundIds`, `TestRemoveIdsFromTable`, `TestCollectAndWriteDetailsNaoEncontrados`, `TestPruneTableToIds`, `TestFetchAllDiscoverIds`, `TestFetchExistingIdsFromSot` | 404 remove de details e providers e falha transitória preserva o registro; grava só a partição afetada, e partição esvaziada apaga os objetos do S3; poda recusa `keep_ids` vazio (`ValueError`) e não toca partições fora do range |
| Repair de duplicatas | `TestRepair{Details,Discover,WatchProviders}Duplicates` | Sem duplicata → não regrava; S3 inacessível não propaga; mantém `processed_date` mais recente (discover: maior `popularity`); providers deduplicam por `(id, provider_type, provider_id)`; `overwrite_partitions` |
| Infra | `TestFetchIdsFromSot`, `TestGetParametersGlue`, `TestWriteJsonToS3` | SQL com filtro de ano; argumentos obrigatórios e opcionais; gravação do payload de changes |

`trigger_glue_job`, `get_resolved_option`, `get_api_secret` e `reuse_existing_translation` são testados em `test/shared_src/`.

## Como executar

```bash
pytest test/glue_details/ -v
pytest test/glue_details/ --cov=app/glue_details --cov-report=term-missing
```

## Cobertura mínima

**100%**, via `--cov-fail-under=100` no `test.yml`.
