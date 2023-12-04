The [NBN Atlas API](https://api.nbnatlas.org/) is very extensive and it can also return JSON with a lot of properties.  Until you understand what the data is about and what all the properties are it can be confusing and a bit off putting. In fact, the NBN Atlas data team often give people the urls endpoints that provide the data that an end user is looking for.

_Note: If you're unsure about which API call to use to get the data you need send us a message and we'll help_

## The most used API endpoint - Occurrence Search
The Occurrence Search endpoint searches through all the occurrence records in the NBN Atlas and returns records that match the search criteria defined through the endpoint parameters. For most React components, its not necessary to know how to build a query, what you are interested in is the data that is returned and this has the same structure no matter what the query is.  and it can get quite complicated (sometimes the NBN Atlas data team provide people with the queries). Here are some examples  of using that end point

## Where to find examples of an endpoint usage
The API documentation usually has an example url and that is all you need to see what data is returned. 

## Keeping programmatic API access simple  and consistent

1. We use hooks to access the API. The hooks are in 

nbn-react-components/src/shared/hooks/nbn-atlas-api

2. We pass complete API urls into components. As people who use the NBN Atlas have API urls that they use to get their data, it makes sense that component used to display aspect of their data, should accept those urls. 

Example 1: the React component OccurrenceList displays the list of search results (occurrences) returned from hitting the Occurrence Search end point, so it requires the endpoint url as a prop: 
```
<OccurrenceList occurrenceSearchApiUrl="[https://records-ws.nbnatlas.org/occurrences/search?q=*:*&fq=species:"Lutra lutra"](https://records-ws.nbnatlas.org/occurrences/search?q=*:*&fq=species:%22Lutra%20lutra%22)" />
```

Example 2: similarly, the component DataResource displays all the data resources that have occurrences returned  from hitting the Occurrence Search endpoint, so it too requires the endpoint url as a prop:  

```
<DataResource occurrenceSearchApiUrl="[https://records-ws.nbnatlas.org/occurrences/search?q=*:*&fq=species:"Lutra lutra"](https://records-ws.nbnatlas.org/occurrences/search?q=*:*&fq=species:%22Lutra%20lutra%22)" />
```

## Example API hook

As discussed, a very useful API end point is [Occurrence search](https://api.nbnatlas.org/#ws3):

![aUntitled 4](https://github.com/nbnuk/nbn-project-hub/assets/57353501/1e33c167-c07b-48ce-8e73-700a8918a704)



That end point accepts a lot of parameters and it returns a lot of data with a lot of JSON properties, see [https://records-ws.nbnatlas.org/occurrences/search?q=*:*&fq=genus:Vulpes](https://records-ws.nbnatlas.org/occurrences/search?q=*:*&fq=genus:Vulpes)


However only a small subset of that data is required in our React components. 

1. create a hook and as its for the Occurrence Search endpoint,  call it useOccurrenceSearch

2. We use SSR to do the fetching so if you are not familiar with that read about it

3. We defined a type called Occurrence that only contains some of the data that is returned  

Now any component requiring a search for occurrence records, simply uses the hook like this:

```
 const { occurrenceSearchResult, error, isValidating } = useOccurrenceSearch(occurrenceSearchApiUrl);
```
