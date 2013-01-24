# Notes on Clojure

Notes on Clojure.

## Sonstiges

[[Coding Standards|http://dev.clojure.org/display/design/Library+Coding+Standards]]

### Improvements for Records and Types ###

[[defrecord+improvements|http://dev.clojure.org/display/design/defrecord+improvements]]

### Use of earmuffs

Use earmuffs only for things intended for rebinding. Don't use a special notation for constants; everything is assumed a constant unless specified otherwise.

### rules for collection access-syntax

Use keyword-first syntax to access properties on objects: 

    (:property object-like-map)
    (:property object-like-map default-value) 

Use collection-first syntax to extract values from a collection (or use get if the collection might be nil).
 
    (collection-like-map key)
    (get collection-like-map key)
    (get collection-like-map key default-value)

### Unit Testing in Clojure

http://nakkaya.com/2009/11/18/unit-testing-in-clojure/

siehe auch Mark Volkmanns Dokumentation

### Update a map atom

    (defn apply-values 
      "Applies f to every value in m and passes f zero or more args"
      [m f & args]
        (reduce (fn [accum [k v]]
          (assoc accum k (apply f v args))
          {}
          m))

    (swap! *game-objects* apply-values update-object)

oder

    (swap! game-objects (fn [objects] (reduce-kv #(assoc % %2 (update-object %3)) {} objects) ))

Which also has the benefit of being safe, unlike any reset!-based update.

oder 

    (swap! game-objects (fn [objects] (into {} (for [[k v] objects] [k (apply f v args)])))

### Calling Convention Benchmarks

Just for fun and possibly to give us some facts to inform API design decisions, I wrote some micro-benchmarks using Hugo Duncan's excellent Criterium library to test the performance of different method calling conventions.

It's an artificial micro-benchmark clearly, so usual caveats apply.
- https://github.com/mikera/matrix-api/blob/master/src/test/clojure/core/matrix/calling_benchmark.clj

Preliminary conclusions:
- Primitive functions and Java interface calls using primitives are fastest (around 2 ns)
- Boxed regular functions, boxed Java interface calls and pre-defined protocol calls are next (around 8ns)
- Protocol calls that have been extended are a bit slower, but still pretty fast (around 14 ns)
- A multi-method that dispatches on class is quite a bit slower  (around 90 ns)
- A multi-method that double-dispatches on [(class a) (class b)] is *much* slower (around 230 ns)
- Reflection really sucks..... (9000 ns)

My takeaway from all this is that we are right to focus on using protocols as the primary dispatch mechanism.