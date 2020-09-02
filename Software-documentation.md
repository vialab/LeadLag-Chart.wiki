# Consilium Maps

## Summary
This wiki is targeted at developers contributing to this project. Here one will find a break down of project internals: classes used, file structure and similar information.

### Built With

- [Node.js](https://nodejs.org/en/)
- [Dimensions.ai](https://www.dimensions.ai/)
- [D3](https://d3js.org/)


### Debugging
Pre-configured debugging configurations for VSCode come with the project.

## Key Features

### Concept
Consilium Maps is an exploratory tool that uses the [Dimensions.ai](https://www.dimensions.ai/) dataset. Cornerstone of this project is the leadlag function. The leadlag function is capable of determining the offset of two frequencies. In other words, the leadlag function determines how much one frequency needs to be translated in order to be aligned with the other.

* * *

## Project Structure

<details><summary>server</summary>
<p>
<b>The node folder is your working directory for the project</b>
</p>
<ul>
<li>
<details><summary>app.js</summary>
<b>Main File</b>
<p>
This file sets up the server.

<b>Notable Info:</b>
<ul>
<li>Uses dotenv</li>
</ul>
</p>
</details>
</li>
<li>
<details><summary>routes.js</summary>
<b>Routing File</b>
<p>
This file is responsible for routing.

<b>Notable Info:</b>
<ul>
<li>Uses two files, erudit.js and queries.js</li>
</ul>
</p>
</details>
</li>
<li>
<details><summary>queries.js</summary>
<b>Dimensions.ai Query File</b>
<p>
This file is responsible querying Dimensions.ai, if you need to add any features involving Dimensions add to this file.

<b>Notable Info:</b>
<ul>
<li>The API key for Dimensions.ai updates every 24 hours, therefore there is an ENV variable that keeps track of when the server needs to query for a new API key</li>
<li>There is a 30 query limit per minute for Dimensions.ai, timer.incrementCalls() is responsible for delaying queries if we have reached our limit. Please add it to all your new API functions that query Dimensions.ai</li>
</ul>
</p>
</details>
</li>
<li>
<details><summary>geolocation.js</summary>
<b>Map loading</b>
<p>
This file is responsible for loading the geographic data from a json file and serving it.
</p>
</details>
</li>
<li>
<details><summary>apicallrestrict.js</summary>
<b>Dimensions Limit Timer Tracker</b>
<p>
This file is responsible for keeping track of how many queries to Dimensions.ai we have done in the last minute.

<b>Notable Info:</b>
<ul>
<li>This file exports the class but given that we only have one key, it might be better to export a singleton</li>
<li>Only create one class per API key</li>
</ul>
</p>
</details>
</li>
</details>
<details><summary>static</summary>
<p>
<b>Frontend</b>
</p>
<ul>
<details><summary>map.js</summary>
<b>Main Entry Point</b>
<p>
This file is responsible for setting up the frontend.
</p>
</details>
</li>
<li>
<details><summary>leadlag.js</summary>
<b>Lead Lag Function</b>
<p>
This is responsible for the lead lag function.
</p>
</details>
</li>
<li>
<details><summary>components.js</summary>
<b>Frontend Components</b>
<p>
This file all of the frontend features in their own classes.

<b>Notable Info:</b>
<ul>
<li>MapObj is the composition class</li>
<li>Any new feature class should be added to the MapObj</li>
<li>Use the constructor to initialize your components</li>
<li>OnScrubberSelection, OnScrubberResize, OnDataUpdateSTDGraph, OnHoverCountryToolTip. These are your main hooks in the MapObj</li>
</ul>
</p>
</details>
</li>
</details>
## Code Supporting Key Features

## Main Panel
![](images/panel.PNG)

## Canada Output Graph
![](images/standardDeviationGraph.PNG)
### Frontend
```javascript
//front.js
prepContainers(); // this function is responsible for clearing the grid and prepping it for new data
drawAllYears(data): // this function is responsible for drawing the new data in the grid
```
### Backend
```javascript
const getGridVisualization = async (req, res);//This function can be used to get the grid view if you already have data in the user table (very useful for making new features) - const requiredInfo = { bins: {}, years: [], isPubmed: false };
const ruleSearch = async (req, res); //This is the rule search api which changes the grid and updates the user table const requireInfo = {bins: {}, years: [], isPubmed: false,};
const search = async function (req, res); //This is the search api which changes the grid and updates the user table const requireInfo = { rule: {}, bins: {}, years: [], term: "", isPubmed: false,};
```
## Rules

![](images/rules.PNG)
### Frontend
```javascript
//manager.js
loadData(  table_name,
  params,
  draw_table = true,
  callback = undefined,
  new_load = true); //this function is called after the rule query is returned form the server. It calls populateTable.

populateTable(
  signals,
  name,
  table,
  links,
  actions,
  schema,
  external_data,
  aliases
); //This function is responsible for drawing the rule tables

showAddRow(); //this is the function that appends another set of rules to the rule table
```
### Backend
```javascript
const deleteRuleSet = async (req, res);//deletes rulesets
const updateRuleSet = async (req, res);//updates rulesets 
const addRuleSet = async (req, res);//add rule sets to user table
const loadRuleSets = async (req, res);//initial load of the rule sets
const updateRule = async (req, res);//update specific rules
const addRule = async (req, res);//add rules
const loadRules = async (req, res);//load rules initially
```
## Header

![](images/toolbar.PNG)
### Frontend
```javascript
//front.js
searchForQuery(); //this is called when the basic search is clicked on the UI
ruleSearch(); //this is called when the rule search is clicked on the UI
//newfront.js
spinIconDb(); //this is called when the db icon is clicked. This sets the current database.
snapshot(); //this is called when the camera icon is clicked.
//dbManager.js
//this contains the current database state. It is where all of the front end differences for pubmed and erudit reside. For example, the citation icon in the range is used for pubmed while in Erudit a T icon is used.
```
### Backend
```javascript
const ruleSearch = async (req, res);//searches the current database for the supplied rules (expected input: const requireInfo = { bins: {},years: [], isPubmed: false,};)
const search = async function (req, res);//searches the current database for the term and range that is specified (expected input: const requireInfo = { rule: {}, bins: {}, years: [], term: "", isPubmed: false,};)
const submitSnapshot = async (req, res); //takes the snapshot and puts it in the snapshot_log table (expected input: const requiredInfo = { selection: [], filters: [], img: "", info: {} }; )

```
## Paper View

![](images/paperview.PNG)

## Paper Overlay

![](images/paperclickPNG.PNG)
### Frontend
```javascript
drawPaperList(
  papers,
  all_max,
  sentenceHits,
  ruleHits,
  local_norm = false
);

drawPapersByIndex(results, local_norm = false);

```
### Backend
```javascript
const getPapers = async (req, res); //gets the papers given the current selection in the grid view (expected input: const requiredInfo = { selections: [], rangeLeft: 0, rangeRight: 0, isPubmed: false,};)
const getPaper = async (req, res); //gets a specific paper, this is used when a user clicks a paper and the overlay pops up with all the information (expected input: let requiredInfo = { paper_id: 0, isPubmed: false };)
```

## Paper Filters

![](images/paperFilter.PNG)
### Frontend
```javascript
//newfront.js
submitFilters(); //called on submit, invokes getFilteredPapers()
addRowToFilterForm(); //called when filter is added
getFilterSuggestions(currentValue, filter, element); //called constantly when a filter field has new data. It is essentially the auto-complete
getFilteredPapers();//gets the data from the server
```
### Backend
```javascript
const getFilterNames = async (req, res);//This function is used for auto-complete in the filter section of the paper view page (expected input: const requiredInfo = { filter: "", currentValue: "", ids: [], isPubmed: false, year: 0, }; )
const getFilteredIDs = async (req, res);//This function will give back the ids that meet the fields that are supplied (expected input: const requiredInfo = { fields: [], ids: [], isPubmed: false, year: 0 };) 
```
## Loading Data

The pubmed data can be loaded in using pubmed_data_loader.py.
The data loader requires a path to be specified when called.
### Example
```console
[zhills@gpu04 Citation-Galaxies]$ nohup python -u pubmed_data_loader.py /Pubmed/non-commercial/ &
```
It is important to make sure that the path points to either the commercial or non-commercial folder in the pubmed dataset. These folders exist in the bulk download of Pubmed. The nohup will ensure you can close the terminal and it will keep running. The & at the end flushes the output buffers to ensure the print functions and errors are being put into the nohup.out file. You can track the progress of the script in the nohup.out file.

## Database Breakdown
### User Tables
![](images/user_schema.PNG)

It is important to note that the user id is constantly used with the snapshot logs and the user rules. The user id is stored in their session and is readily available in any api call through req.session.userId. The user passwords are encrypted using bcrypt it is extremely important not to change that. The tables that store the user's work is named after the user's id. For example, if Arthur's id is 3 his table would be user_temp_table_3.
### Pubmed Tables
![](images/pubmed_text_schema.PNG)
![](images/pubmed_meta_schema.PNG)
![](images/pubmed_data_schema.PNG)

The arrangement of the data in the tables is for a specific purpose of reducing overhead for calculations. The search query heavily relies on analyzing the data residing in the pubmed_text tables. By moving all of the pubmed_meta and pubmed_data into their own tables it requires significantly less overhead for the searches. The meta info is used specifically in the paper view page for [filtering papers](#paper-filters) and displaying the meta information in the [paper overlay](#paper-overlay). Furthermore, by separating the meta from the other data it is much easier to accomplish the task of filtering the papers and getting specific meta information with much less overhead. Lastly, the one caveat is when exporting the data everything has to be joined together and prepped to be downloaded. The way the database is currently setup it hinders the download process. One thing to look into in the future is some way of alleviating the overhead caused by exporting the data. The data is separated into year specific tables for the ability to use parallel processing to achieve better performance for the queries. I would highly recommend keeping the data separated into years.
### Erudit Tables
![](images/erudit_text_schema.PNG)
![](images/erudit_meta_schema.PNG)
![](images/erudit_data.PNG)

The arrangement of the erudit data follows the exact same layout as Pubmed. Erudit does not need to be separated this way; however, it was done to ensure consistency between the two sets of data. If their is time the backend could be refactored to support erudit in a different database schema, although I am not sure what the benefit of that would be.

## Common Developer Questions

### How do I load new pubmed data in?

The first task is to create three new tables in the database: pubmed_meta_2021, pubmed_text_2021, pubmed_data_2021. The next step is to use the pubmed_data_loader.py and pass the directory that contains the new data in it. After the data has loaded in delete any records that don't have citations in it. 
```sql
delete from pubmed_text_2021 where citations_full_text_sentences is null;
```
Next go to statics.js and change the max_year.

```javascript
//statics.js
const STATICS = {
    YEAR_SPAN = { min_year: 2003, max_year: 2020 },
};

```
Your new data is now available to be analyzed by users!

### How do I add new code to the frontend?

Due to Citation Galaxy having 3 separate major version the front end has had a lot of code changed/altered/removed or added. Currently, newfront.js is your safe haven to avoid the legacy code. Add your new code to newfront.js and initialize or add your hooks in the function setupEventHandlers().

### Where is the session data stored?

The session data is stored on the Postgres database. The application was developed for horizontal scaling in mind in order for this project to actually have a full scale deployment utilizing technology like AWS. Therefore, the session data must be stored in the database in order to be sync to all of the node applications in the horizontal axis. In the current deployment at the university there is 4 node.js apps running for this project. 

### What information resides within the user session?

The session currently contains the user's session.id which is their unique session id, their email, their user id in the database, and their socketId which is responsible for two way communication with the client. Any information about the user that is needed application wide can be stored in the session data. However, you want the session data to be lightweight, so please do not put large arrays of data in the session.

### What is the purpose of using Socket.IO?

Due to the amount of time some of the analytics takes to process progress bars are an essential. There is no way to send multiple messages through https requests in a non cumbersome or verbose way.  This is where socket.IO shines. Each client has its own socketId that is generated when they log in. That socketId is one's gateway to sending information to the user. Currently, there is one channel setup for communication between the user and the server and that channel is "progress". If more information needs to be shared between the user and the server one could generate a new channel to send information through. The SocketManager is responsible for all socket based communications which is located in socketManager.js.
