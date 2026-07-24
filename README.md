## CM<sup>2</sup>: a Cloud Monetary Cost Model for Document-Based NoSQL Databases

A work by *Matteo Francia, Enrico Gallinucci, Matteo Golfarelli, Alessandra Lumini* (all from the University of Bologna, Italy), submitted to the Journal of Big Data.

### Repository structure

- src/main/resources
    - *domain_onlinestore.py*: contains the definition of the OnlineStore use case (entities and relationships, attributes, and all cardinalities)
    - *test_collection_queries.py*: contains the definition of the collections and queries used for experiments
        - `collections_paper` defines the collections for the OnlineStore use case, uploaded to CosmosDB; `indexes_paper` defines the indexes for the same collections; `qps_paper` defines the 18 queries used in the experimental section
        - `collections_paper_ex`, `indexes_paper_ex`, and `qps_paper_ex` define (conceptually) the same things, but limitedly to the smaller examples made in the paper
- src/main/python
    - *utils.py*: contains the core definition of all cost functions and utils that ultimately define the cost model
    - *cost_model.ipynb*: contains the code to run the cost model on the OnlineStore use case

### Contact

Feel free to address any questions to enrico.gallinucci {at} unibo.it
