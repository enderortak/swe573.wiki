This document includes investigation results of how to use Wikidata API.

Basic Information and Links
------------------------------

[Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page) is a free and open knowledge base that can be read and edited by both humans and machines.

There are a set of java clients to use wiki data apis. Among these client libraries one of the most used is Wikidata Toolkit.

The Wikidata Toolkit is an open-source Java library for using data from Wikidata and other Wikibase sites. Its main goal is to make it easy for external developers to take advantage of this data in their own applications. The project started in early 2014, supported by an Individual Engagement Grant of the Wikimedia Foundation. The original project proposal envisions features for loading data from dumps or through the MediaWiki action API, as well as query functionalities to access and analyse the data.

Wikidata Toolkit can be downloaded from maven repository.

Usage
--------------
This code block below gets entities from wiki data api and prints basic information about the entities

```java
  import java.util.Collections;
  import java.util.List;
  import org.wikidata.wdtk.datamodel.interfaces.PropertyIdValue;
  import org.wikidata.wdtk.wikibaseapi.WbSearchEntitiesResult;
  import org.wikidata.wdtk.wikibaseapi.WikibaseDataFetcher;
  import org.wikidata.wdtk.wikibaseapi.apierrors.MediaWikiApiErrorException;
  
  public class CustomExample {
  
    public static void main(String[] args) throws MediaWikiApiErrorException {
  
      printDocumentation();
      final WikibaseDataFetcher wbdf = WikibaseDataFetcher.getWikidataDataFetcher();
  
      // Only site links from English Wikipedia:
      wbdf.getFilter().setSiteLinkFilter(Collections.singleton("enwiki"));
  
      // Only labels in French:
      wbdf.getFilter().setLanguageFilter(Collections.singleton("en"));
  
      // No statements at all:
      wbdf.getFilter().setPropertyFilter(Collections.<PropertyIdValue>emptySet());
  
      final List<WbSearchEntitiesResult> entitiesResults = wbdf.searchEntities("Climate Change");
  
      for (WbSearchEntitiesResult result : entitiesResults) {
        System.out.println("******************************");
        System.out.println("Successfully retrieved data for: " + result.getEntityId());
        System.out.println("Title:  " + result.getTitle());
        System.out.println("Label:  " + result.getLabel());
        System.out.println("Url:  " + result.getUrl());
      }
    }
  
    public static void printDocumentation() {
      System.out.println("********************************************************************");
      System.out.println("*** Wikidata Toolkit: CustomExample");
      System.out.println("*** ");
      System.out.println("*** This program fetches individual data using the wikidata.org API.");
      System.out.println("*** It does not download any dump files.");
      System.out.println("********************************************************************");
    }
  }
```
This is the result of the example code:
```
		********************************************************************
		*** Wikidata Toolkit: CustomExample
		*** 
		*** This program fetches individual data using the wikidata.org API.
		*** It does not download any dump files.
		********************************************************************
		******************************
		Successfully retrieved data for: Q125928
		Title:  Q125928
		Label:  climate change
		Url:  //www.wikidata.org/wiki/Q125928
		******************************
		Successfully retrieved data for: Q7942
		Title:  Q7942
		Label:  global warming
		Url:  //www.wikidata.org/wiki/Q7942
		******************************
		Successfully retrieved data for: Q27701830
		Title:  Q27701830
		Label:  Climate Change
		Url:  //www.wikidata.org/wiki/Q27701830
		******************************
		Successfully retrieved data for: Q58392920
		Title:  Q58392920
		Label:  Climate change
		Url:  //www.wikidata.org/wiki/Q58392920
		******************************
		Successfully retrieved data for: Q57395548
		Title:  Q57395548
		Label:  Climate Change
		Url:  //www.wikidata.org/wiki/Q57395548
		******************************
		Successfully retrieved data for: Q57126198
		Title:  Q57126198
		Label:  Climate change
		Url:  //www.wikidata.org/wiki/Q57126198
		******************************
		Successfully retrieved data for: Q58222839
		Title:  Q58222839
		Label:  Climate Change
		Url:  //www.wikidata.org/wiki/Q58222839
```
According to information above, we can make request to wikipedia api. This API provides cacheable and straightforward access to Wikimedia content and data, in machine-readable formats. For example the request below can be creted a simple java rest client.
```
 curl -X POST --header 'Content-Type: multipart/form-data' --header 'Accept: text/html; charset=utf-8; profile="https://www.mediawiki.org/wiki/Specs/HTML/2.1.0"' -F  -F html=html -F csrf_token=1111 -F  -F  -F   'https://en.wikipedia.org/api/rest_v1/page/html/Climate_Change'
```
This returns an html page. According to these information a wiki data client should be created under the project as a module or a library.
```SQL
SELECT ?item ?itemLabel 
WHERE 
{
  ?item wdt:P31 wd:Q146.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```

|Item|Cat Name|
|------|--------|
|[wd:Q378619](http://www.wikidata.org/entity/Q378619) | CC|
|[wd:Q498787](http://www.wikidata.org/entity/Q498787) | Muezza|
|[wd:Q677525](http://www.wikidata.org/entity/Q677525) | Orangey|
|[wd:Q851190](http://www.wikidata.org/entity/Q851190) | Mrs. Chippy|
|[wd:Q1050083](http://www.wikidata.org/entity/Q1050083) | Catmando|