# Metabase Client 
## Welcome to the Metabase Client wiki!
========================

A python wrapper for Metabase API
All the function terminology is the same as the [Metabase Documentation](https://www.metabase.com/docs/latest/api-documentation.html) is using for example : 

if Metabase API dashboard has a GET API request then Metabase Client wrapper class also using the same function name as
**dashboard().get()** to call for more read the wiKi Below.

***


Index

1. Installation
2. Usage
3. Addon's


***


Installation

`pip install MetabaseClient`



***


Usage

- import py package

    `import MetabaseClient as MC`

- init client

    `client = MC.Client()`

    `client.authenticate(url,username,password)`

    or

    `client = MC.Client(url,username,password)`

    or

    `client = MC.Client(url,token)`


- Stored Queries or Cards

    `client.card().get()`
    
    or

    `# get(card_id)`

    `client.card().get(555)`


- Stored dashboard

    `client.dashboard().get()`

    or

   `# get(card_id)`
   `client.dashboard().get(555)`

- Get Utils

    **Note Utils Function Required Admin Access**

    `client.utils()`

    `client.utils().bug_report_details()`

    `client.utils().logs()`

    `client.utils().random_token()`

    `client.utils().stats()`

    `client.utils().password_check(password)`



***

Metabase Addon's

Metabase Addon's are special function written using core Metabase API. 

- import py package

    `from MetabaseClient.Addon import SearchCard`

- SearchCard Features

- init 

   `search = SearchCard(url = 'url',username = 'email',password = 'pass')`

   1. Keyword Search: This allows its user to search storied SQL queries containing parameter keyword.
     

      Search Algo: Simple for loop search with find str class function

      Usange: `search.search_by_keyword('st_intersect')`









