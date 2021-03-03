# Welcome to the GCBS 5084 Wikipage

## A very brief introduction to working with Unix: *March 4th, 2021*


All questions regarding this work can be directed to:  
**Gustavo A. Ramírez**  
ramirezg@westernu.edu  

## What is a directory?

<details>
<summary>Click here to check your answer </summary>
<br>
A directory is a literal address!
<br><br>
<pre>
&lt;details&gt;
&lt;summary&gt;How do I dropdown?&lt;&#47;summary&gt;
&lt;br&gt;
This is how you dropdown.
&lt;&#47;details&gt;
</pre>
</details>



```{!}
count_tab_phy <- otu_table(count_tab, taxa_are_rows=T)
tax_tab_phy <- tax_table(tax_tab)
ASV_physeq <- phyloseq(count_tab_phy, tax_tab_phy)
ASV_physeq
```