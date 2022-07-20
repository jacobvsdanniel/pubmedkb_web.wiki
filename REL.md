| Keyword | Explanation |
| :-: | :-- |
| annotation | One of the four: <br /> ["odds_ratio", [OR, CI, p-value]] <br /> ["rbert_cre", [relation, confidence]] <br /> ["spacy_ore", [subject, predicate, object]] <br /> ["openie_ore", [subject, predicate, object]] |
| head/tail | [entity type, entity ID, entity name] |
| evidence | [head, tail, annotation, PMID, sentence] |

| API | Explanation |
| :-- | :-- |
| kb.get_evidence_ids_by_pmid() | return evidence IDs with the input PMID |
| kb.get_evidence_ids_by_entity() | return evidence IDs with the input entity as their head or tail |
| kb.get_evidence_ids_by_pair() | return evidence IDs with the input entity pair as their head and tail |
| kb.get_evidence_by_id() | return evidence |

### kb.get_evidence_ids_by_pmid(), kb.get_evidence_ids_by_entity(), kb.get_evidence_ids_by_pair()

```python
# entity keys can be type_id_name, type_id, or type_name
pmid = "29323258"
e1_key, e1 = "type_name", ("SNP", "rs4925")
e2_key, e2 = "type_id", ("Disease", "MESH:D012871")

# evidence_id_list = kb.get_evidence_ids_by_pmid(pmid)
# evidence_id_list = kb.get_evidence_ids_by_entity(e1, key=e1_key)
evidence_id_list = kb.get_evidence_ids_by_pair((e1, e2), key=(e1_key, e2_key))

logger.info(f"evidence IDs for ({e1}, {e2}): {evidence_id_list}")
```

```
2022/07/20 - INFO - __main__ - evidence IDs for (('SNP', 'rs4925'), ('Disease', 'MESH:D012871')): [4311748055, 4311749431, 4311749544, 4311749671, 4311749788, 4311751156, 4311751269, 4311751396, 4311751513, 4311751632, 4311754260, 4311754373, 4311754500, 4311754617]
```

### kb.get_evidence_by_id()

```python
# can return annotation_id/sentence_id instead of annotation/sentence
evidence_id = evidence_id_list[0]
logger.info(f"[REL] get evidence for evidence ID {evidence_id}")
head, tail, annotation, pmid, sentence = kb.get_evidence_by_id(
    evidence_id, return_annotation=True, return_sentence=True,
)
annotator, annotation = annotation
logger.info(f"evidence {evidence_id}: head={head} tail={tail}")
logger.info(f"evidence {evidence_id}: annotator={annotator} annotation={annotation}")
logger.info(f"evidence {evidence_id}: pmid={pmid} sentence={sentence}")
```

```
2022/07/20 - INFO - __main__ - evidence 4311748055: head=['SNP', 'CorrespondingGene:9446', 'rs4925'] tail=['Disease', 'MESH:D012871', 'skin lesions']
2022/07/20 - INFO - __main__ - evidence 4311748055: annotator=rbert_cre annotation=['Cause-associated', '89.5%']
2022/07/20 - INFO - __main__ - evidence 4311748055: pmid=29323258 sentence=The results indicated that subjects who carried at least one C allele for GSTO1 rs11191979 polymorphism, at least one A allele for GSTO1 rs2164624, at least one A allele for GSTO1 rs4925, the AG genotype for GSTO2 rs156697, the AG genotype or at least one G allele for GSTO2 rs2297235 or the GG genotype or at least one G allele for PNP rs3790064 had an increased risk of arsenic-related skin lesions.
```
