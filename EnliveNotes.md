# EnliveNotes

Select a value of a given attribute. Given

    <a class="x" href="yyy">123</a> 

using selector

    (select snippet [:a.x #(attr? % :href)]) 

  