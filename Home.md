# pubmedKB web: API document

See [demo.py](https://github.com/jacobvsdanniel/pubmedkb_web/blob/main/demo.py) for a full running example.

## NEN

| Keyword | Explanation |
| :-: | :-- |
| query | a text string entered by user |
| name | a text string tagged as a named entity in the literature |
| alias | a name tagged with the same entity type and ID as another name |

| API | Explanation |
| :-- | :-- |
| kb.nen.get_names_by_query() | search for names similar to the input query |
| kb.nen.get_ids_by_name() | return entity types and IDs ever tagged to the input name |
| kb.nen.get_aliases_by_id() | return aliases sharing the same input entity type and ID |

### kb.nen.get_names_by_query()

```python
query = "V600E"
name_similarity_list = kb.nen.get_names_by_query(
    query,
    case_sensitive=False,
    max_length_diff=1,
    min_similarity=0.85,
    max_names=20,
)
for name, similarity in name_similarity_list:
    logger.info(f"{name}: {similarity:.1%}")
```

```
2022/07/20 - INFO - __main__ - V600E: 100.0%
2022/07/20 - INFO - __main__ - V 600E: 90.9%
2022/07/20 - INFO - __main__ - V600 E: 90.9%
2022/07/20 - INFO - __main__ - V600-E: 90.9%
2022/07/20 - INFO - __main__ - V600: 88.9%
2022/07/20 - INFO - __main__ - V60E: 88.9%
2022/07/20 - INFO - __main__ - 600E: 88.9%
```

### kb.nen.get_ids_by_name()

```python
name = "V600E"
type_id_frequency_list = kb.nen.get_ids_by_name(name)
for _type, _id, frequency in type_id_frequency_list:
    logger.info(f"{name} is tagged by (type: {_type}, ID: {_id}) {frequency:,} times in literature")
```

```
2022/07/20 - INFO - __main__ - V600E is tagged by (type: ProteinMutation, ID: tmVar:p|SUB|V|600|E) 12,046 times in literature
2022/07/20 - INFO - __main__ - V600E is tagged by (type: ProteinMutation, ID: HGVS:p.V600E) 12,046 times in literature
2022/07/20 - INFO - __main__ - V600E is tagged by (type: ProteinMutation, ID: CorrespondingGene:673) 11,801 times in literature
2022/07/20 - INFO - __main__ - V600E is tagged by (type: ProteinMutation, ID: RS#:113488022) 11,617 times in literature
2022/07/20 - INFO - __main__ - V600E is tagged by (type: ProteinMutation, ID: CA#:123643) 11,617 times in literature
2022/07/20 - INFO - __main__ - V600E is tagged by (type: ProteinMutation, ID: VariantGroup:0) 11,460 times in literature
```

### kb.nen.get_aliases_by_id()

```python
_type, _id = "ProteinMutation", "HGVS:p.V600E"
alias_frequency_list = kb.nen.get_aliases_by_id(_type, _id, max_aliases=10)
for alias, frequency in alias_frequency_list:
    logger.info(f"(type: {_type}, ID: {_id}) is tagged to {alias} {frequency:,} times in literature")
```

```
2022/07/20 - INFO - __main__ - (type: ProteinMutation, ID: HGVS:p.V600E) is tagged to V600E 12,046 times in literature
2022/07/20 - INFO - __main__ - (type: ProteinMutation, ID: HGVS:p.V600E) is tagged to BRAFV600E 4,433 times in literature
2022/07/20 - INFO - __main__ - (type: ProteinMutation, ID: HGVS:p.V600E) is tagged to p.V600E 331 times in literature
2022/07/20 - INFO - __main__ - (type: ProteinMutation, ID: HGVS:p.V600E) is tagged to BrafV600E 97 times in literature
2022/07/20 - INFO - __main__ - (type: ProteinMutation, ID: HGVS:p.V600E) is tagged to p.Val600Glu 41 times in literature
2022/07/20 - INFO - __main__ - (type: ProteinMutation, ID: HGVS:p.V600E) is tagged to Val600Glu 29 times in literature
2022/07/20 - INFO - __main__ - (type: ProteinMutation, ID: HGVS:p.V600E) is tagged to BRafV600E 20 times in literature
```

## REL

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