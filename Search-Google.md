This tutorial introduces NodeBot RPA and creates a flow that demonstrates search a keywork on google.com and writing to csv file.
## How to extract data
#### 1. Add an inject node
#### 2. Open a blank browser
Add a Web New Session node
#### 3. Navigate to http://www.google.com
Add a Web Navigate to node. Enter http://www.google.com to URL field.
#### 4. Search nodered
Add a Web Send Keys node. Enter //input[@name="q"] to element field and nodered{ENTER} to text field. [How to inspect elements](https://github.com/nodebotrpa/bot/wiki/Web-Inspector)
#### 5. Get result count
Add a Web Get Element node. Choose count action, Enter //body[1]/div[5]/div[2]/div[9]/div[1]/div[2]/div[1]/div[2]/div[2]/div[1]/div[1]/div to element field, enable wait until visible property and resultCount to variable name field. Count of search result will return to msg.payload .
#### 6. Initialize counters
Add function node. 
~~~
flow.set('counter',1);
flow.set('max',parseInt(msg.payload));
return msg;
~~~
#### 6. Generate title xpath
Add function node. There is an advertisement at first record.
~~~
if (flow.get('counter')==1) {
    msg.payload = '//body[1]/div[5]/div[2]/div[9]/div[1]/div[2]/div[1]/div[2]/div[2]/div[1]/div[1]/div[1]/div[1]/div[1]/div[1]/a[1]/h3[1]';
} else {
    msg.payload = '//body[1]/div[5]/div[2]/div[9]/div[1]/div[2]/div[1]/div[2]/div[2]/div[1]/div[1]/div['+flow.get('counter')+']/div[1]/div[1]/a[1]/h3[1]'
}
~~~
return msg;

