hillHacksDBpedia.txt



http://hillhacks.in/2015

Thanks for the interest. Please check these resources:

http://dbpedia.org/snorql/

http://wiki.dbpedia.org/
http://en.wikipedia.org/wiki/DBpedia
https://www.youtube.com/watch?v=OM6XIICm_qo
https://www.youtube.com/results?search_query=dbpedia
http://dbpedia.org/snorql/
http://www.cambridgesemantics.com/semantic-university/sparql-by-example
https://code.google.com/p/tdwg-rdf/wiki/Beginners6SPARQL#6.2.1.2._Querying_DBpedia
http://wiki.dbpedia.org/Applications
http://wiki.dbpedia.org/projects/sgvizler
http://sgvizler.googlecode.com/svn/release/0.5/example/index.html
https://www.drupal.org/project/wt_dbpedia

//working - Find me 100 example concepts in the DBPedia dataset

select distinct ?Concept where {[] a ?Concept} LIMIT 100


http://en.wikipedia.org/wiki/
http://dbpedia.org/page/

- Semantic Web
- Resource Description Framework
- DBpedia
- Web Ontology (OWL)
- Ontology
	- Classes
		- Properties

- Relationship between a DBpedia page and a Wikipedia page
- The Wikipedia Infobox

- Interest Areas
	- Countries Data
	- Entomology
	- Celestial Bodies
	- Himalayan Earthquakes
	- Browser / Software
	- Operating Systems

- Basic Queries
- Complex Queries
- Applications

=================================================================================================================

Your topic can be programmable art,
All we ask is you go deep into your chosen topic – what is the point of it? What are the different parts and how do they interact? What are the biggest issues and what are the useful or harmful side-effects? What are the political or social implications? And perhaps, how can it work better?


Do more with Wikipedia - Welcome to DBpedia !

When Tim Berners-Lee created the World Wide Web in 1989, he revoltuionized the way information was technically described. He coined the word "the Semantic Web". "The Semantic Web provides a common framework that allows data to be shared and reused across application, enterprise, and community boundaries".
The Resource Description Format (RDF) is a general method for conceptual description or modeling of information that is implemented in web resources.
DBpedia is a RDF version of the information in Wikipedia.

We love using Wikipedia as a source of reliable knowledge and reference. But what if we wanted to a detailed data-analysis of the facts mapped in Wikipedia. There comes DBpedia. By using a query language like SPARQL, you can throw the coolest and most complex questions to the Wikipedia data-set...and wuala...get amazing result-sets !

Whats more...you can push the result-sets into the coolest visualizations...and get more insights.

This session takes you from the start....what is the Semantic Web ? What is RDF, ontology, classes, properties, triples...There are hidden animals in the Semantic Web too...OWLs and TURTLEs...we unearth all of them as basic concepts.

The best way to grasp DBpedia is too pick an interest area in Wikipedia.
Everyone who has worked in a domain, has used Wikipedia to research that domain...so just take that "example" domain to understand DBpedia.
We will run basic quereis in SPARQL to ask cool questions in that domain
Then we can run complex queries to research the data in the domain
and then display the results in visualizations to get better insights into that domain...or even other related domains

You will realize how the RDF structure of Wikipedia is formed, the effort it takes into making the mappings and the awesome result-sets it throws up.
Wikipedia content is growing exponentially, and RDF of Wikipedia is far behind, so there is a lot of work to be done to fill the gap.
It is extremely addictive for the Wikipedia nerd...beware of Wikipedia overload !

Lets take Wikipedia to the next level...lets DBpedia !


==================================================================================================================

//working - Find me 100 example concepts in the DBPedia dataset

select distinct ?Concept where {[] a ?Concept} LIMIT 100



DBpedia Use Case 1 - Land-locked Countries - http://en.wikipedia.org/wiki/Switzerland

//working - Find me all landlocked countries with a population greater than 15 million. DISPLAY-QUERY

PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>        
PREFIX type: <http://dbpedia.org/class/yago/>
PREFIX prop: <http://dbpedia.org/property/>
SELECT ?country_name ?population
WHERE {
    ?country a type:LandlockedCountries ;
             rdfs:label ?country_name ;
             prop:populationEstimate ?population .
    FILTER (?population > 15000000) .
}

// working - Find me all landlocked countries with a population greater than 15 million (revisited), with the highest population country first DISPLAY-QUERY

PREFIX type: <http://dbpedia.org/class/yago/>
PREFIX prop: <http://dbpedia.org/property/>
SELECT ?country_name ?population
WHERE {
    ?country a type:LandlockedCountries ;
             rdfs:label ?country_name ;
             prop:populationEstimate ?population .
    FILTER (?population > 15000000 &&
            langMatches(lang(?country_name), "EN")) .
} ORDER BY DESC(?population)


========================================================================================================

DBpedia Use Case 2 - Entomology - http://en.wikipedia.org/wiki/Johan_Christian_Fabricius

//working

PREFIX dbpprop: <http://dbpedia.org/property/>

DESCRIBE ?x WHERE {
 ?x dbpprop:binomial "Diatraea saccharalis"@en.
 }


//working - The resulting display should provide a table of 10 species for which the binomial authority was Fabricus. Note that because the resources are described by the Wikipedia page names, there is no consistency in the URIs - some are given as scientific names and some are given as common names. CRITERIA-QUERY

PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?y WHERE {
 ?y dbpedia-owl:binomialAuthority dbres:Johan_Christian_Fabricius.
 }

limit 10

//working The results show all of the triples that describe the 5 or so Apidae species described by Fabricus which have articles in Wikipedia. You should note that DBpedia routinely provides the language attribute for literals


PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

DESCRIBE ?x WHERE {
 ?x dbpedia-owl:family dbres:Apidae.
 ?x dbpedia-owl:binomialAuthority dbres:Johan_Christian_Fabricius.
 }

===============================================================================================================

DBpedia Use Case 3 - Celestial Bodies -  http://en.wikipedia.org/wiki/Vega

//working

PREFIX dbpprop: <http://dbpedia.org/property/>

DESCRIBE ?x WHERE {
 ?x dbpprop:constell "Orion"@en.
 }

// working


PREFIX dbpprop: <http://dbpedia.org/property/>

DESCRIBE ?x WHERE {
 ?x dbpprop:constell "Lyra"@en.
 }


//working 50 Celestial bodies in the constellation Lyra CRITERIA-QUERY

PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?star WHERE {
 ?star dbpprop:constell dbres:Lyra.
 }

limit 50


//working Celestial bodies where the apparent magnitude is less than 6 and ordered by magnitude in default ascending order CRITERIA-QUERY

PREFIX dbpedia0: <http://dbpedia.org/ontology/>
PREFIX dbpedia2: <http://dbpedia.org/property/>

SELECT ?body ?magnitude WHERE {
?body a dbpedia-owl:CelestialBody.
?body dbpprop:appmagV ?magnitude.
FILTER (?magnitude < 6)
}

ORDER BY ?magnitude

//working stars where the apparent magnitude is less than 6 and ordered by magnitude in default ascending order CRITERIA-QUERY

PREFIX dbpedia0: <http://dbpedia.org/ontology/>
PREFIX dbpedia2: <http://dbpedia.org/property/>

SELECT ?body ?magnitude WHERE {
?body a dbpedia-owl:Star.
?body dbpedia2:appmagV ?magnitude.
FILTER (?magnitude < 6)
}

ORDER BY ?magnitude

==================================================================================================================

DBpedia Use Case 4 - Earthquakes in Himalayan regions - http://en.wikipedia.org/wiki/Geology_of_the_Himalaya

//working 100 earthquake articles of India CRITERIA-QUERY

SELECT ?y WHERE {
 ?y dcterms:subject category:Earthquakes_in_India
 }

limit 100

//working 200 Indian earthquakes where the magnitude was greater than 6 CRITERIA-QUERY

SELECT ?name ?magnitude WHERE {
 ?name dcterms:subject category:Earthquakes_in_India. ?name dbpprop:magnitude ?magnitude.FILTER (?magnitude > 6)
 }

limit 200


//working 200 Indian earthquakes with casualties where the magnitude was greater than 6 CRITERIA_QUERY AND DISPLAY QUERY

SELECT ?name ?casualties ?magnitude WHERE {
 ?name dcterms:subject category:Earthquakes_in_India. ?name dbpprop:casualties ?casualties. ?name dbpprop:magnitude ?magnitude.FILTER (?magnitude > 6)
 }

limit 200

//working Indian earthquakes with casualties, type where the magnitude was greater than 6 CRITERIA_QUERY AND DISPLAY QUERY

SELECT ?name ?casualties ?type ?magnitude WHERE {
 ?name dcterms:subject category:Earthquakes_in_India. ?name dbpprop:casualties ?casualties. ?name dbpprop:type ?type  .?name dbpprop:magnitude ?magnitude.FILTER (?magnitude > 6)
 }



//working 200 Indian earthquakes with casualties, type, grs where the magnitude was greater than 6 CRITERIA_QUERY AND DISPLAY QUERY

SELECT ?name ?casualties ?type ?magnitude ?grs WHERE {
 ?name dcterms:subject category:Earthquakes_in_India. ?name dbpprop:casualties ?casualties. ?name dbpprop:type ?type. ?name grs:point ?grs  .?name dbpprop:magnitude ?magnitude.FILTER (?magnitude > 6)
 }

limit 200


//working 200 Indian earthquakes with name, epicenter and magnitude greater than 0 CRITERIA_QUERY AND DISPLAY QUERY

SELECT ?name ?epicenter WHERE {
 ?name dcterms:subject category:Earthquakes_in_India. ?name dbpprop:casualties ?casualties. ?name dbpprop:type ?type. ?name grs:point ?grs. ?name dbpprop:epicenter ?epicenter  .?name dbpprop:magnitude ?magnitude.FILTER (?magnitude > 0)
 }

limit 200

=====================================================================================================

http://www.wihg.res.in

=====================================================================================================

DBpedia Usr Case 1 - Land-locked Countries - http://en.wikipedia.org/wiki/Switzerland

DBpedia Use Case 2 - Entomology - http://en.wikipedia.org/wiki/Johan_Christian_Fabricius

DBpedia Use Case 3 - Celestial Bodies -  http://en.wikipedia.org/wiki/Vega

DBpedia Use Case 4 - Earthquakes in Himalayan regions - http://en.wikipedia.org/wiki/Geology_of_the_Himalaya

DBpedia Use Case 5 - Types of Web Browsers http://en.wikipedia.org/wiki/Web_browser

DBpedia Use Case 6 - List of Operating Systems http://en.wikipedia.org/wiki/List_of_operating_systems

----------------------------------------------------

DBpedia Use Case 1 - understanding Linux Distributions http://en.wikipedia.org/wiki/Linux_distribution

DBpedia Use Case 2 - understanding Apache Software Foundation projects http://en.wikipedia.org/wiki/List_of_Apache_Software_Foundation_projects







=====================================================================================================

http://en.wikipedia.org/wiki/2015_Nepal_earthquake

dbpedia.org/page/2015_Nepal_earthquake

=====================================================================================================




=====================================================================================================

HillHacksBorwser.txt




http://hillhacks.in/2015


DBpedia Use Case 2 - Web Browser - 
http://en.wikipedia.org/wiki/Web_browser
http://dbpedia.org/page/Web_browser

//working

PREFIX dbpprop: <http://dbpedia.org/property/>

DESCRIBE ?x WHERE {
 ?x dcterms:subject category:Web_browsers
 }


//working list of all articles in Wikipedia that are in the genre Web Browser CRITERIA-QUERY

PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?y WHERE {
 ?y dbpprop:genre dbres:Web_browser.
 }



//working list of all articles in Wikipedia that are in the genre Web Browser and their engines DSIPLAY-QUERY

PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?browser_name ?browser_engine WHERE {
 ?browser_name dbpprop:genre dbres:Web_browser. ?browser_name dbpprop:engine ?browser_engine. 
 }



//not working


	PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
	PREFIX dbpprop: <http://dbpedia.org/property/>
	PREFIX dbres: <http://dbpedia.org/resource/>

	SELECT ?y WHERE {
	 ?y dbpprop:engine dbres:Gecko_(software).
	 }

	limit 10


//working gives a new result called Netstep - http://en.wikipedia.org/wiki/Netstep - http://dbpedia.org/page/Netstep CRITERIA-QUERY

PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?y WHERE {
 ?y dbpprop:engine dbres:Gecko.
 }

limit 10


//working The results show 50 browsers that run on OS X CRITERIA-QUERY

PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?x WHERE {
 ?x dbpprop:genre dbres:Web_browser. ?x dbpprop:operatingSystem dbres:OS_X. 
 }

limit 50

//not working The results show 50 browsers and their operating systems

PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?browser_name ?os WHERE {
 ?browser_name dbpprop:genre dbres:Web_browser; dbpprop:operatingSystem ?os.
 }

limit 50



===============================================================================================================

//working 
was supposed to be web browsers - the languages they are available in - turned out to be
softwares and the languages they are available in

PREFIX dbpedia0: <http://dbpedia.org/ontology/>
PREFIX dbpedia2: <http://dbpedia.org/property/>

SELECT ?software_name ?languages_available WHERE {
?software_name dbpprop:languageCount ?languages_available.
}

ORDER BY ?software_name


==================================================================================================================


//working 
was supposed to be web browsers - the languages they are available in - turned out to be
softwares and the languages they are available in where the software is available in less than 10 languages
 

PREFIX dbpedia0: <http://dbpedia.org/ontology/>
PREFIX dbpedia2: <http://dbpedia.org/property/>

SELECT ?software_name ?languages_available WHERE {
?software_name dbpprop:languageCount ?languages_available.FILTER (?languages_available < 10)
}

ORDER BY ?software_name


=====================================================================================================


// not working


PREFIX dbpedia0: <http://dbpedia.org/ontology/>
PREFIX dbpedia2: <http://dbpedia.org/property/>

SELECT ?browser_name ?type WHERE {
?browser_name dbpprop:name. dbpprop:genre dbpedia:Web_browser ?type
}

ORDER BY ?browser_name


PREFIX dbpedia0: <http://dbpedia.org/ontology/>
PREFIX dbpedia2: <http://dbpedia.org/property/>

SELECT ?browser_name WHERE {
?browser_name dbpprop:genre "News_aggregator"
}



=======================================================================================================

HillhacksOS.txt




http://hillhacks.in/2015

DBpedia Use Case 6 - List of Operating Systems http://en.wikipedia.org/wiki/List_of_operating_systems

// working describe OS triples

PREFIX dbpprop: <http://dbpedia.org/property/>

DESCRIBE ?x WHERE {
 ?x a yago:Os105302422.
 }



//working describe a list of all articles in Wikipedia that are in the subject and categorized as ARM operating systems

PREFIX dbpprop: <http://dbpedia.org/property/>

DESCRIBE ?x WHERE {
 ?x dcterms:subject category:ARM_operating_systems.
 }



//working list of all articles in Wikipedia that are in the platform ARM Architecture with their OS family CRITERIA-QUERY AND DISPLAY QUERY

PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?os_name ?family_name WHERE {
 ?os_name dbpprop:supportedPlatforms dbres:ARM_architecture. ?os_name dbpprop:family ?family_name. 
 }



=========================================================================================================
9 Cyber-security categories here:
=========================================================================================================


PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?y WHERE {
 ?y dcterms:subject category:Computer_security_exploits.
 }


PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?y WHERE {
 ?y dcterms:subject category:Internet_security.
 }


PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?y WHERE {
 ?y dcterms:subject category:Software_bugs.
 }


PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?y WHERE {
 ?y dcterms:subject category:Side_channel_attacks.
 }

PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?y WHERE {
 ?y dcterms:subject category:2014_in_computer_science.
 }

SELECT ?property ?hasValue ?isValueOf
WHERE {
  { <http://en.wikipedia.org/wiki/Duqu> ?property ?hasValue }
  UNION
  { ?isValueOf ?property <http://en.wikipedia.org/wiki/Duqu> }
}

PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?y WHERE {
 ?y dcterms:subject category:Web_security_exploits.
 }

PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?y WHERE {
 ?y dcterms:subject category:Trojan_horses.
 }

PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?y WHERE {
 ?y dcterms:subject category:Spyware.
 }

PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?y WHERE {
 ?y dcterms:subject category:Social_engineering_(computer_security).
 }


PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?y WHERE {
 ?y dcterms:subject category:Computer_network_security.
 }

PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?y WHERE {
 ?y dcterms:subject category:Computer_security_procedures.
 }

I have queried DBpeida on 9 cyber-security categories to get around 500 different Wikipedia articles on cyber-security.
Interested people my contact me to know more.

========================================================================================

PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?y WHERE {
 ?y dcterms:subject category:JavaScript_libraries.
 }



category:JavaScript_libraries


PREFIX dbpedia-owl: <http://dbpedia.org/ontology/>
PREFIX dbpprop: <http://dbpedia.org/property/>
PREFIX dbres: <http://dbpedia.org/resource/>

SELECT ?y WHERE {
 ?y dbpedia-owl:genre dbres:List_of_content_management_frameworks.
 }




dbpedia-owl:genre	
dbpedia:Blog
dbpedia:Community
dbpedia:Content_management_system
dbpedia:List_of_content_management_frameworks
