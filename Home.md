<a name="Overview"></a>
<br />
********************************************
## 1. Overview

oneM2M REST api.

<a name="Features"></a>
<br />
********************************************
## 2. Features

* Eclipse oneM2M

<a name="Installation"></a>
<br />
********************************************
## 3. Installation

> $ npm install om2m-rest --save

<a name="Usage"></a>
<br />
********************************************
## 4. Usage

```js
var Om2m = require('om2m-rest');

// initialize om2m configuration 
var om2m = new Om2m('192.168.1.112', 8282, 'mn-ces', 'my-mn', 'admin', 'admin');

// create your application 
om2m.createApp('MY_SENSOR', 'my_sensor', 'Type/sensor', false, function (err, msg) {
    console.log(msg);
});

// create your container 
om2m.createCont('MY_SENSOR', 'DATA', 10, function (err, msg) {
    console.log(msg);
});

// create your content instance 
om2m.createApp('MY_SENSOR', 'DATA', temperature, { sensorValue: 25.6 }, function (err, msg) {
    console.log(msg);
});
```

<a name="Om2mClass"></a>
<br />
********************************************
## 5. Om2mClass
Exposed by `require('coap-node')`.  
  
* An instance of this class is denoted as **om2m** in this document. 

<a name="API_Om2m"></a>
<br />
********************************************
### new Om2m(host, port, type, name, username, password)
Create a new instance of Om2m class.

**Arguments:**  

1. `host` (_String_): Target host address.  
2. `port` (_String_): Target port. 
3. `type` (_String_): Type of the target. 
4. `name` (_String_): Name of the target.  
5. `username` (_String_): Usernameof the target.
6. `password` (_String_ | _Number_): Password of the target.

**Returns:**  

* (_Object_): om2m.

**Examples:** 

```js
var Om2m = require('om2m-rest');

// initialize om2m configuration 
var om2m = new Om2m('192.168.1.112', 8282, 'mn-ces', 'my-mn', 'admin', 'admin');
```

<a name="API_getResc"></a>
<br />
********************************************
### getResc([callback])


**Arguments:**  

1. `callback` (_Function_): `function (err, msg) { }`, where `msg` is the response to tell whether this request is successful.  

**Returns:**  

* (none)

**Examples:** 

```js
om2m.getResc(function (err, msg) {
    console.log(msg);
});
```

<a name="API_createApp"></a>
<br />
********************************************
### createApp(appName, api, lbl, rr[, poa[, callback]])


**Arguments:**  

1. `appName` (_String_): .
2. `api` (_String_): .
3. `lbl` (_String_): .
4. `rr` (_Boolean_): .
5. `poa` (_String_): .
6. `callback` (_Function_): `function (err, msg) { }`, where `msg` is the response to tell whether this request is successful.  

**Returns:**  

* (none)

**Examples:** 

```js
// `rr` is false
om2m.createApp('MY_SENSOR', 'my_sensor', 'Type/sensor', false, function (err, msg) {
    console.log(msg);
});

// `rr` is trun
om2m.createApp('MY_SENSOR', 'my_sensor', 'Type/sensor', trun, 'http://192.168.1.110:1400', function (err, msg) {
    console.log(msg);
});
```

<a name="API_createCont"></a>
<br />
********************************************
### createCont(appName, contName, mbs[, callback])


**Arguments:**  

1. `appName` (_String_): .
2. `contName` (_String_): .
3. `mbs` (_String_ | _Number_): .
4. `callback` (_Function_): `function (err, msg) { }`, where `msg` is the response to tell whether this request is successful.  

**Returns:**  

* (none)

**Examples:** 

```js
om2m.createCont('MY_SENSOR', 'DATA', 10, function (err, msg) {
    console.log(msg);
});
```

<a name="API_createDataInst"></a>
<br />
********************************************
### createDataInst(appName, contName, category, value[, callback])


**Arguments:**  

1. `appName` (_String_): .
2. `contName` (_String_): .
3. `category` (_String_): .
4. `value` (_Object_): .
5. `callback` (_Function_): `function (err, msg) { }`, where `msg` is the response to tell whether this request is successful.  

**Returns:**  

* (none)

**Examples:** 

```js
om2m.createDataInst('MY_SENSOR', 'DATA', temperature, { sensorValue: 25.6 }, function (err, msg) {
    console.log(msg);
});
```

<a name="API_createDescInst"></a>
<br />
********************************************
### createDescInst(appName, contName, category, value[, callback])


**Arguments:**  

1. `appName` (_String_): .
2. `contName` (_String_): .
3. `category` (_String_): .
4. `value` (_Array_): .
5. `callback` (_Function_): `function (err, msg) { }`, where `msg` is the response to tell whether this request is successful.  

**Returns:**  

* (none)

**Examples:** 

```js
om2m.createDescInst('MY_SENSOR', 'DATA', temperature, [ 'getValue' ], function (err, msg) {
    console.log(msg);
});
```