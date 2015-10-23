# Mechanical Tsar

![Mechanical Tsar](wiki/dustalov/mtsar/images/Logo.png)

## Dashboard

![Dashboard](wiki/images/Dashboard.png)

## Architecture

Worker, Application, Engine.

### Programming Interface

The API of Mechanical Tsar is designed in the RESTful style. Since that it is oftenly changed, it is reasonable to consider the `http://<server>:<port>/application.wadl` description as the only trustworthy source. However, it is represented at the [[API]] page.

## Processors

### Worker Rankers

* Zero (`mtsar.processors.worker.ZeroRanker`)
* Random (`mtsar.processors.worker.RandomRanker`)

### Task Allocators

* Random (`mtsar.processors.task.RandomAllocator`)
* Inverse Count (`mtsar.processors.task.InverseCountAllocator`)
* Fixed Number (`mtsar.processors.task.FixedNumberAllocator`)

### Answer Aggregators

* Random (`mtsar.processors.answer.RandomAggregator`)
* Majority Voting (`mtsar.processors.answer.MajorityVoting`)
* [Karger, Oh & Shah](http://pubsonline.informs.org/doi/abs/10.1287/opre.2013.1235) (`mtsar.processors.answer.KOSAggregator`)

## Citation

If you publish work that uses Mechanical Tsar, please cite it as follows:

* Ustalov, D.: [A Crowdsourcing Engine for Mechanized Labor](http://dx.doi.org/10.15514/ISPRAS-2015-27%283%29-25). Proceedings of the Institute for System Programming, Vol. 27(3), 351–364 (2015)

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