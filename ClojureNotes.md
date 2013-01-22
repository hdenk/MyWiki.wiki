# Notes on Clojure

Notes on Clojure.

## Sonstiges

[[Coding Standards|http://dev.clojure.org/display/design/Library+Coding+Standards]]

### 1.3 Improvements for Records and Types ###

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

