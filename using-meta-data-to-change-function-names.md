spec-tacular has default conventions for naming constructors, predicates, and core.typed types.  These defaults can be overwritten on a per-namespace or per-spec basis using meta-data.

TL;DR - look at [spark.spec-tacular.meta-test](https://github.com/SparkFund/spec-tacular/blob/develop/test/spark/spec_tacular/meta_test.clj).

Currently, it is possible to override the constructor, predicate, and type aliases name for a single spec or all specs in a namespace.

```clj
(ns my-ns
 {....
  :spec-tacular
  {:ctor-name-fn  (fn [s] ....)
   :huh-name-fn   (fn [s] ....)
   :alias-name-fn (fn [s] ....)}
  ....}
  (:require ....))
```
Each function should expect a string and return a string, and are `eval`uated so plan accordingly.

These names can be overriden on a per-spec basis in a similar fashion.

```clj
(defspec
  ^{:ctor-name  "mk-my-spec"
    :huh-name   false ;; fall back to default
    :alias-name "my-spec-type"}
  my-spec
  ....)
```

The spec-level meta-data has higher priority than the namespace-level meta-data.