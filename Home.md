[automatic/Siena_College.xml.ttl](https://github.com/timrdf/wikipedia/blob/master/data/automatic/Siena_College.xml.ttl) could tie to http://data.nytimes.com/:

```
<http://data.nytimes.com/27380202229840606462>
    nyt:associated_article_count "9"^^<http://www.w3.org/2001/XMLSchema#int> ;
    nyt:first_use "2006-07-07"^^<http://www.w3.org/2001/XMLSchema#date> ;
    nyt:latest_use "2009-03-23"^^<http://www.w3.org/2001/XMLSchema#date> ;
    nyt:number_of_variants "1"^^<http://www.w3.org/2001/XMLSchema#int> ;
    nyt:search_api_query "http://api.nytimes.com/svc/search/v1/article?query=+nytd_org_facet%3A%5BSiena+College%5D&rank=newest&fields=abstract,author,body,byline,classifiers_facet,column_facet,date,day_of_week_facet,des_facet,desk_facet,fee,geo_facet,lead_paragraph,material_type_facet,multimedia,nytd_byline,nytd_des_facet,nytd_geo_facet,nytd_lead_paragraph,nytd_org_facet,nytd_per_facet,nytd_section_facet,nytd_title,nytd_works_mentioned_facet,org_facet,page_facet,per_facet,publication_day,publication_month,publication_year,section_page_facet,small_image_height,small_image_url,small_image_width,source_facet,title,url,word_count,works_mentioned_facet"^^<http://www.w3.org/2001/XMLSchema#string> ;
    nyt:topicPage <http://topics.nytimes.com/top/reference/timestopics/organizations/s/siena_college/index.html> ;
    a skos:Concept ;
    owl:sameAs <http://data.nytimes.com/siena_college_org>, <http://dbpedia.org/resource/Siena_College>, fb:en.siena_college ;
    skos:inScheme nyt:nytd_org ;
    skos:prefLabel "Siena College"@en .
```