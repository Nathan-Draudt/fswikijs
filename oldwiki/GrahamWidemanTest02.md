= Test of some wiki markup features. =
Emphasis:  ''italics''; '''bold'''; '''''bold italics'''''; ''mixed '''bold''' and italics''; horizontal rule:

----
Headings:

= Title 1 =
== Title 2 ==
=== Title 3 ===
==== Title 4 ====
===== Title 5 =====
=== Lists: ===
 * space and one of
  * bullets;
  * 1., a., A., i., I. numbered items;
  * 1.#n start numbering at n;
 * space alone indents.

=== Links: ===
JoinCapitalizedWords; [[brackets and double quotes]]; url; [url]; [url label].

=== Tables: ===
 * | | cell text
 * | | | | cell text spanning two columns | |
 * no trailing white space allowed after tables or titles.

==== Simple table: ====
||1 ||2 ||
||3 ||4 ||


General table layout and HTML like options::
||||||<tablewidth="80%" tablestyle="border-collapse:collapse"style="text-align:center">'''Heading''' ||
||cell 1 ||cell2 ||cell 3 ||
||<|2>spanning rows ||||<bgcolor="'#E0E0FF'" style="text-align:center">spanning 2 columns ||
||<rowbgcolor="#FFFFE0">cell2 || ||




Cell width::
||narrow ||<99%  style="text-align:center">wide ||




Spanning rows and columns::
||<style="text-align:center" |2>2 rows ||row 1 ||
||row 2 ||
||||row 3 over 2 columns ||




Alignment::
||<style="text-align:left">left ||<style="text-align:center;vertical-align:top" |3>top ||<style="text-align:center;vertical-align:bottom" |3>bottom ||
||<style="text-align:center">centered ||
||<style="text-align:right">right ||




Colors::
||<#FF8080>red ||<#80FF80>green ||<#8080FF>blue ||
||<style="vertical-align:top"><#FF8080> red ||<#80FF80>green ||<#8080FF>blue ||
||<#FF8080><^> red ||<#80FF80>green ||<#8080FF>blue ||
||<#FF8080 style="vertical-align:top">red ||<#80FF80>green<<BR>>next line ||<#8080FF>blue ||




GrahamWidemanTest01

External link:  [[http://moinmo.in/HelpOnEditing/|MoinMoin help]]

----
Some --(Strikethrough)-- did it work?

------
Test of edit save xxx

------
Zeke is making a test edit
