# Notes on Clojure

Notes on Clojure.

## Sonstiges

[[Coding Standards|http://dev.clojure.org/display/design/Library+Coding+Standards]]

### Improvements for Records and Types ###

[[defrecord+improvements|http://dev.clojure.org/display/design/defrecord+improvements]]

### Clojure Libs and Namespaces: require, use, import, and ns ###

[[Clojure Libs and Namespaces|http://blog.8thlight.com/colin-jones/2010/12/05/clojure-libs-and-namespaces-require-use-import-and-ns.html]]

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

### Passing parameters to functions

    (defn somefn
      [req1 req2 ;required params
       & {:keys [a b c d e] ;optional params
          :or {a 1 ;optional params with preset default values other than the nil default
                      ; b takes nil if not specified on call
                c 3 ; c is 3 when not specified on call
                d 0 ; d is 0 --//--
                      ; e takes nil if not specified on call
               }
          :as mapOfParamsSpecifiedOnCall }]
      (println req1 req2 mapOfParamsSpecifiedOnCall a b c d e)
      )

    => (somefn 9 10 :b 2 :d 4)
    9 10 {:b 2, :d 4} 1 2 3 4 nil
    nil
    => (somefn)
    ArityException Wrong number of args (0) passed to: funxions$somefn  clojure.lang.AFn.throwArity         (AFn.java:437)
    => (somefn 9 10)
    9 10 nil 1 nil 3 0 nil
    nil
    => (somefn 9 10 :x 123)
    9 10 {:x 123} 1 nil 3 0 nil
    nil
    => (somefn 9 10 123)
    IllegalArgumentException No value supplied for key: 123  clojure.lang.PersistentHashMap.create (PersistentHashMap.java:77)
    => (somefn 9 10 123 45)
    9 10 {123 45} 1 nil 3 0 nil
    nil

### Using Functions ->, ->>, ->as

Note, that as-> is meant to be used as the only threading form. In your example you'd want to replace the initial ->> with as->.

For example, given

    (-> [[1 1 1] 2 3] (nth 0))

I might want to add an operation that doesn't happen to have an adequate signature (sequence functions tend to not be thread-first friendly). You can't just add:

    (-> [[1 1 1] 2 3] (nth 0) (map inc)) ;; fail

And neither can be solved by adding a lambda:

    (-> [[1 1 1] 2 3] (nth 0) #(map inc %)) ;; fail

Clojure 1.5's as->, though, can come to the rescue.

    (-> [[1 1 1] 2 3] (nth 0) (as-> x (map inc x))) ;; cool

Now, I only wish 1.5 came with as->> macro! Its implemetation is trivial anyway.

    (defmacro as->> [name & body]
      (let [[b v] ((juxt butlast last) body)]
        `(let [~name ~v]
           ~@b)))

    (->> [1 2 3] (as->> _ (nth _ 0)))

But wait ... There is no need for as->> because Lambda does solve it ... -> extra parens around the lambda:

    (-> [[1 1 1] 2 3] (nth 0) (#(map inc %)))