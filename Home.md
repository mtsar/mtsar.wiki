# Mechanical Tsar

## Dashboard

![Dashboard](wiki/images/Dashboard.png)

## Architecture

Worker, Application, Engine.

### Programming Interface

The API of Mechanical Tsar is designed in the RESTful style. Since that it is oftenly changed, it is reasonable to consider the `http://<server>:<port>/application.wadl` description as the only trustworthy source. However, it is represented at the [[API]] page.

## Processors

### Worker Rankers

* Zero Ranker (`mtsar.processors.worker.ZeroRanker`)
* Random Ranker (`mtsar.processors.worker.RandomRanker`)

### Task Allocators

* Random Allocator (`mtsar.processors.task.RandomAllocator`)

### Answer Aggregators

* Random Picking (`mtsar.processors.answer.RandomAggregator`)
* Majority Voting (`mtsar.processors.answer.MajorityVoting`)

## Citation

If you publish work that uses Mechanical Tsar, please cite it as follows:

* TBP.

```
@inproceedings{Ustalov:15:,
  author    = {Ustalov, Dmitry},
  title     = {{}},
  booktitle = {},
  pages     = {},
  year      = {2015},
  language  = {english},
}
```

## Acknowledgements

This work is partially supported by the Russian Foundation for the Humanities, project № 13-04-12020 “New Open Electronic Thesaurus for Russian”.