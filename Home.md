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

* Ustalov, D.: [A Crowdsourcing Engine for Mechanized Labor](http://www.ispras.ru/en/proceedings/isp_27_2015_3/isp_27_2015_3_351/). Proceedings of the Institute for System Programming, Vol. 27(3), 351–364 (2015)

```latex
@article{Ustalov:15:ispras,
  author    = {Ustalov, D.},
  title     = {{A Crowdsourcing Engine for Mechanized Labor}},
  journal   = {Proceedings of the Institute for System Programming},
  pages     = {351--364},
  volume    = {27},
  number    = {3},
  year      = {2015},
  address   = {Moscow},
  publisher = {ISP RAS},
  url       = {http://www.ispras.ru/proceedings/docs/2015/27/3/isp\_27\_2015\_3\_351.pdf},
  issn      = {2220-6426},
  doi       = {10.15514/ISPRAS-2015-27(3)-25},
  language  = {english},
}
```

## Acknowledgements

This work is partially supported by the Russian Foundation for the Humanities, project № 13-04-12020 “New Open Electronic Thesaurus for Russian”.