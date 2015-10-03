One feature spec-tacular offers that does not immediately translate to Datomic is `:link`.  We found that we often wanted to specify which instances should be linked into another instance only by reference, and others that should always be copied into another instance by value.  A field being "linked" is not reflected in the Datomic schema itself, but functions like `create!`, `assoc!`, etc. treat linked fields differently.


#### Instances that wrap Datomic entities are treated differently than other instances.

Using the schema from the [README.md](https://github.com/SparkFund/spec-tacular/blob/develop/README.md),
```clj
(let [conn-ctx {:conn (schema/to-database! (schema/from-namespace *ns*))})]
      mb (create! conn-ctx (mailbox {:has-mail? true}))]
  ....)
```

The function `create!` adds the mailbox to the database and returns a representation of the entity as the instance `mb` that has a `:db-ref` field,

```clj
  (:db-ref mb) ; => {:eid ....}
```
that contains the datomic `:db/id` of the wrapped Datomic entity.  Mailboxes that wrap _Datomic_ mailboxes are different than a mailbox with the same fields that does _not_ wrap a Datomic entity.  For example, the original mailbox is no longer `=` to `mb`.  

#### spec-tacular's default behavior is to add sub-instances "by value"

If we try to create a `House` using `mb`, we see the "by value" passing in action.
```clj
  (let [h (create! conn-ctx (house {:mailbox mb}))]
    (not= (:mailbox h) mb) ; => true
    (refless= (:mailbox h) mb) ; => true
    (not= (:db-ref (:mailbox h)) (:db-ref mb)) ; => true
    ....)
```
Even though `mb` is a representation of a Datomic entity, when we try to create a `House` using it, spec-tacular implicitly creates a new copy of `mb` and places it as a sub-instance in the new `House`. 

Note that this behavior _only occurs_ when interfacing with Datomic.  If we had simply added `mb` to a field of a house locally (without calling `create!`), we would would get the same mailbox back.

```clj
  (let [h (house {:mailbox mb}))] ;; no create!
    (= (:mailbox h) mb) ; => true
    (refless= (:mailbox h) mb) ; => true
    (= (:db-ref (:mailbox h)) (:db-ref mb)) ; => true
    ....)
```

#### Change the default behavior by using `:link` to pass "by reference"

The default behavior can be overwritten by using a `:link` option in a `defspec`.  For example, the `occupants` field of a `House` is a `:link`, and acts as such:

```clj
  (let [cthulhu (create! conn-ctx (porcupine))
        h (create! house {:occupants [cthulhu]})]
    (= (first (:occupants h)) cthulhu) ; => true
    ....)
```

If the instance being `:link`ed is not already on the database (i.e. does not have a `:db-ref`) then it is created as if it was being passed by value.

It's possible to set multiple fields to be `:link`s at once when defining a spec, much like `:require` in a namespace definition.

```clj
(defspec Favorites
  (:link [cat-gifs ....]
         [websites ....]))
```