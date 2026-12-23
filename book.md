
[__SOURCE](README.md)
# ${cont_model} Controller Function Manual - Open API

<div style="max-width: fit-content;">

{% hint style="warning" %}

We are not responsible for any damage or problems that arise from using an API that is not officially mentioned in the ${cont_model} Open API manual.

{% endhint %}

</div>

<div style="max-width: fit-content;">

{% hint style="warning" %}

Signals transmitted from external equipment, high-level control systems, or networks do not fall within the direct control of the manufacturer.  
Consequently, the manufacturer assumes no liability for any operational failures, malfunctions, or accidents caused by these signals, and all associated responsibilities rest solely with the user.

{% endhint %}

</div>

[__SOURCE](0-about-this-manual/README.md)
# About the Manual

[__SOURCE](0-about-this-manual/precautions.md)
# Precautions

{% include file="en/precautions.md" %}

[__SOURCE](0-about-this-manual/safety-notice.md)
# Safety Cautions

{% include file="en/safety-notice.md" %}

[__SOURCE](0-intro/README.md)
# 0. Intro

You can check the basic information related to ${cont_model} Open API below.

[0.1 About ${cont_model} Open API](./1-concept/README.md) <br>
[0.2 Required prior knowledge](./2-prerequisite/README.md) <br>
[0.3 Sample code](./3-sample-code/README.md) <br>
[0.4 Simple API call without coding](./4-api-test/README.md)<br>
[0.5 Precautions Before Starting](./5-caution/README.md)

[__SOURCE](0-intro/1-concept/README.md)
## 0.1 About ${cont_model} Open API

In this document, HD Hyundai Robotics publishes an API for application developers to easily monitor and remotely control the robot controller (hereafter referred to as ${cont_model}).<br>
This enables developers to read and write ${cont_model} data without requiring a thorough comprehension of the source code used in ${cont_model} development.<br>
The image below will help you better grasp the role of Open API.

<img src="../../_assets/05_open_api_flow.png" style="max-height: 22vh;">

The parts marked in orange in the picture above show the role of Open API.

|Arrow sign|Description|
|:---|:---|
|`Solid line`|This means that the `developer` (`client`) `requests` information to `${cont_model}` (`server`) using one of four methods (GET, POST, PUT, DELETE).|
|`Dotted line`|This means that the `controller` that `received` the `request` `sends back` the appropriate `response` in json or text format.|

In this way, developers can use the Open API in the document to remotely control or monitor their desktops, laptops, tablet PCs, etc. connected via ${cont_model} and Ethernet based on http and REST API.


<br><br>


#### Be sure to check before you start!

* The current document is written based on ${cont_model} Open API schema version `5`. You can check it through [API](../../1-version/1-get/1-api_ver.md).

* For developers who are familiar with developing HTTP REST API client functions, you can skip from [0.2 Required prior knowledge](../2-prerequisite/README.md) to [0.4 Simple API call without coding](../4-api-test/README.md).


{% hint style="warning" %}

The APIs described in this document are supported starting from `${cont_model} V60.24-00` unless otherwise specified.

Please note that URLs and properties not specified in this document may change without notice in the same API version.

{% endhint %}

[__SOURCE](0-intro/2-prerequisite/README.md)
## 0.2 Required prior knowledge

In order to utilize Open API,you must first understand how to use the ${cont_model} controller.  
Please refer to the manual below or take training at the HD Hyundai Robotics Joint Training Center.

- [${cont_model} Robot Controller Operation Manual](https://hrbook-hrc.web.app/#/view/doc-hi6-operation/en-tp630/README?cont_model=${cont_model})

<br>

Open API is an HTTP-based REST API.Various development languages provide libraries for calling REST API (aka RESTful API),  
and many developers use them to develop programs. Unless you are an experienced developer,  
you must be familiar with the basic concepts of how web-based service calls and responses are made, as mentioned in [0.1 About ${cont_model} Open API](../1-concept/README.md).

In this regard, please refer to the points below.

* If you are unfamiliar with the simple API-related explanation below or are not an expert with  
extensive development experience in applying it, please study first and then use the document.
* If you need to learn, please learn how to code client functions through REST API calls.

<br>


{% hint style="warning" %}

We do not accept inquiries about how to code conventional REST API clients.

We are not responsible for any damages or problems arising from the use of APIs not officially mentioned in the ${cont_model} Open API manual.

{% endhint %}

---- 

#### 0.2.1 What is an API?

`API` (Application Programming Interface) is a `set of definitions and protocols` for building and  integrating application software ([ref](https://www.redhat.com/en/topics/api/what-are-application-programming-interfaces)).  
This is how the user sends a `request structured in a particular way` and the provider's software `responds` to it.  
This allows you to communicate with products or services you don't know how to specifically develop, and simplifies application development, saving time and money.

<br>


#### 0.2.2 What is REST API?

`REST` (Representational State Transfer) is a `software architecture` that imposes conditions on how an API behaves.  
`REST API` refers to an API that follows the REST architecture style. Also called RESTful API ([ref](https://aws.amazon.com/what-is/restful-api/)).  
By communicating through HTTP requests, it performs standard database functions (CRUD) such as Create, Read, Update, and Delete records within the resource.  

Developers often implement RESTful APIs using four common Hypertext Transfer Protocol (HTTP) methods ([ref](https://aws.amazon.com/what-is/restful-api/#seo-faq-pairs#what-restful-api-client-contain)).

- `GET` : Clients use GET to access resources that are located at the specified URL on the server. They can cache GET requests and send parameters in the RESTful API request to instruct the server to filter data before sending.
- `POST` : Clients use POST to send data to the server. They include the data representation with the request. Sending the same POST request multiple times has the side effect of creating the same resource multiple times.
- `PUT` : Clients use PUT to update existing resources on the server. Unlike POST, sending the same PUT request multiple times in a RESTful web service gives the same result.
- `DELETE` : Clients use the DELETE request to remove the resource. A DELETE request can change the server state. However, if the user does not have appropriate authentication, the request fails.

[__SOURCE](0-intro/3-sample-code/README.md)
## 0.3 Sample code

Various development languages provide libraries for calling REST APIs.  
To learn how to use it, you can easily search and refer to the technical documentation for each development language.

- In this document, we will only explain the calls to the GET and POST methods using C# and python.

- Let's assume you are making a request to a ${cont_model} controller with IP address 192.168.1.150.

[__SOURCE](0-intro/3-sample-code/1-csharp.md)
#### 0.3.1 Sample code - C#

This document uses `Newtonsoft.Json`, a library for JSON parsing.  
If it is not installed in your Visual Studio project, please install it using NuGet Package Manager.

* [Newtonsoft.Json License info](https://github.com/JamesNK/Newtonsoft.Json/blob/master)

1) Open `project` properties
2) `Manage NuGet Packages...`
3) Find `Json.NET (James Newton-King)` in `Online/nuget.org` and install it. 
   (If you receive a message that installation is not possible because the version of NuGet Package Manager is too low, select `TOOLS/Extensions and Updates...` from the main menu and update NuGet from Updates..)

```csharp
using System;
using System.Net;
using System.IO;
using Newtonsoft.Json;
using Newtonsoft.Json.Linq;

var respText = string.Empty;

var uri = "http://192.168.1.150:8888";
var path = "/project/control/ios/dio/do_val";
var query = "?type=dob&blk_no=2&sig_no=3";

var request = (HttpWebRequest)WebRequest.Create(uri+path+query);
request.Method = "GET";
request.Timeout = 5 * 1000; // 5 sec

using (var resp = (HttpWebResponse)request.GetResponse())
{
	var respStream = resp.GetResponseStream();
	using (var sr = new StreamReader(respStream))
	{
		respText = sr.ReadToEnd();
	}
}

var jobj = JObject.Parse(respText);
var str = "fb2.do3=" + jobj["val"].ToString();
Console.WriteLine(str);
```

You can check out the executable C# WinForms sample program containing the above source code through the Github link below.
> Link : [https://github.com/hyundai-robotics/OpenAPI](https://github.com/hyundai-robotics/OpenAPI)

[__SOURCE](0-intro/3-sample-code/2-python.md)
#### 0.3.2 Sample code - python

The example code mainly describes `a. synchronous request`.


||Synchronous|Asynchronous|
|:---|:---|:---|
|blocking|`a. Synchronous request`||
|non-blocking||`b. Asynchronous request`|

Differences between the two methods can have serious consequences for TPs and controllers, such as:
1. Due to frequent synchronous function calls in the UI thread, the UI may not run smoothly and may freeze (`Hanging problem`). 
2. If no response is received due to a problem on the server (controller) side, the application UI may freeze (`Hanging problem`).

	
Therefore, when developing actual applications, please write your code in an asynchronous manner.  
- Please note that the python script example written in the ${cont_model} Open API description is written synchronously for easy understanding.  


<br>

##### a. Synchronous request
Synchronous is a request method in a blocking state in which other tasks cannot be executed until one request is completed and a response is received.  
A widely used library for `synchronous` HTTP requests in Python is `requests`.
If you do not have the `requests` library, you can install it through the Python package manager.  
	
```sh
$pip install requests
```

- Please keep in mind that if you do not receive a response when communicating or if it takes a long time to receive a response, the possibility of a hanging problem may be very high.

```python
# sync.py - Synchronous, getting and setting user IO output values
import requests
import time

url='http://192.168.1.150:8888'
head = {'Content-Type': 'application/json; charset=utf-8'}
path = '/project/control/ios/dio/do_val'
query = {'type': 'dob', 'blk_no': 2, 'sig_no': 3 }

# (POST) set fb2.do3 value
val = 0x79
req_body = { 'type': 'dob', 'blk_no': 2, 'sig_no': 3, 'val' : val }
start_time = time.time()
resp = requests.post(url + path, headers=head, json=req_body)
end_time = time.time()
print('[post]', hex(val), 'to fb2.do3', f"Time taken: {end_time - start_time} seconds")

# (GET) get fb2.do3 value
total_start_time = time.time()
for _ in range(5):
    start_time = time.time()
    resp = requests.get(url + path, headers=head, params=query)
    end_time = time.time()
    resp_body = resp.json()
    print('[get]', hex(resp_body['val']), 'from fb2.do3', f"Time taken: {end_time - start_time} seconds")
total_end_time = time.time()
print(f"total request time : {total_end_time - total_start_time} seconds")
```
```bash
$python sync.py
[post] 0x79 to fb2.do3 Time taken: 0.004312038421630859 seconds
[get] 0x79 from fb2.do3 Time taken: 0.05764031410217285 seconds
[get] 0x79 from fb2.do3 Time taken: 0.06277251243591309 seconds
[get] 0x79 from fb2.do3 Time taken: 0.0634009838104248 seconds
[get] 0x79 from fb2.do3 Time taken: 0.06106710433959961 seconds
[get] 0x79 from fb2.do3 Time taken: 0.04711771011352539 seconds
total request time : 0.292741060256958 seconds
```

[__SOURCE](0-intro/4-api-test/README.md)
## 0.4 Simple API call without coding

If you use Open API while developing a client application like [previous example code](../3-sample-code/README.md), you can easily call the API without coding.  
Through this calling process, you can check whether the request worked properly and what data is returned in response.  
There are several ways to do this. This section covers two representative ones.

<br>

#### 0.4.1 Using `postman`

`postman` is a widely used API testing platform around the world.
Postman's `workspace` function enables project-level API testing and history tracking, and is equipped with language-specific code snippets and intuitive UI.
Simple usage instructions can be found in [1.4.1 Requesting POST in Postman](../4-api-test/1-postman.md).


<br>


#### 0.4.2 Using `Web Browser`

Simple `get` requests can be made easily and quickly through a web browser.  
Additionally, you can use your web browser's extension to directly call `get` requests and other API requests and view the results.  
You can check simple usage instructions in [1.4.2 Calling API from web browser](../4-api-test/2-web-browser.md).

[__SOURCE](0-intro/4-api-test/1-postman.md)
#### 0.4.1 Requesting POST in Postman

On this page, use `postman` to call the `POST` request of the REST API and check the result.  
Additionally, simple UI configuration helps you understand how to use it.

<br>

##### a. Main UI composition

You can check the main UI composition through the picture below.

<img src="../../_assets/01_postman_desc.png" style="max-height: 55vh;">

<blockquote>

(1) You can simply create a request request through the `+` button. </br>
(2) This is a space to enter information about the `request`. </br>
(3) This is a space to check information about `response`. </br>
(4) This is a space to check the `Code snippet` for each language that is automatically generated by applying the `request` url. </br>

</blockquote>

<br>

##### b. Testing POST Requests

1. `Request Header`  
	- Enter the `Key`, `Value` below in the Headers tab.
  	- About `Content-Type` ([ref](https://blog.postman.com/what-are-http-headers/#Content-type))
	<br><img src="../../_assets/02_postman_headers.png" style="max-height: 14vh;">

<br>

2. `Request Body`  
	- Select API method as `POST` and enter URL.
	- The `cur_prog_cnt` URL is `http://<controller IP>:<HTTP port>/project/context/tasks/0/cur_prog_cnt`. Use `tasks/0` instead of the legacy `tasks[0]` notation shown in the screenshots.
	- Use `ext_sel: 1` in remote mode or `ext_sel: 0` in manual mode, and test only while the program is stopped.
	- Click the `Body` tab and enter the `body-parameter` you want to request. ([8.2.1 `task/cur_prog_cnt` - request body](../../8-task/2-post/1-cur_prog_cnt.md))
	- Click `Send`  
		<img src="../../_assets/03_postman_post.png" style="max-height: 30vh;">

<br>

3. `Response` and `Code snippet`
	- `request` If the request is completed normally, `HTTP Status` responds with `200 OK` as shown below.([HTTP Status](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status))
	- You can also check the `Code snippet` for each language to which the URL is applied.  
		<img src="../../_assets/04_postman_post_result_check.png" style="max-height: 52vh;">  
		<blockquote>

		`(1) Response body` : response from the `post` request ([8.2.1 `task/cur_prog_cnt` - response body](../../8-task/2-post/1-cur_prog_cnt.md))</br>
		`(2) Python Code snippet` : codes for `post` request in python.  

		</blockquote>

[__SOURCE](0-intro/4-api-test/2-web-browser.md)
#### 0.4.2 Calling API from web browser  

###### a. Make a simple `GET` request

`get` requests can be checked more simply and quickly through a web browser. The order is as follows:
1. Open web browser
2. Enter the server-side url of the `get` request in the address bar.
	- The server-side URL begins with `http://<IP address of ${cont_model} controller>:<http communication port>`, followed by the path and query appropriate for the information you want to extract.
	- ex) ```http://192.168.1.150:8888/project/control/ios/dio/do_val?type=dob&blk_no=2&sig_no=3```
3. The page for that URL opens and a response is output as shown below.
	```json
	{
		"_type" : "JObject",
		"val" : -99
	}
	```

<br>

###### b. Calling API with `extension`
If you use Chrome or Edge browsers, you can test APIs other than `get` requests through the Chrome extension.  
The following extension program is an API tester used by many developers around the world.
- Chrome extension program : [Talend API Tester](https://chromewebstore.google.com/detail/talend-api-tester-free-ed/aejoelaoggembcahagimdiliamlcdmfm)  

Through this program, you can easily call various APIs like `postman`.

<img src="../../_assets/06_Talend_api_tester.png" style="max-height: 80vh;">

<blockquote>

`(1) Requests/Senarios` : You can set whether to test calls to one API or create a scenario with multiple APIs and test them sequentially.<br>
`(2) Request` : Enter your request.  
`(3) Response` : You can check the response to your request.  
`(4) History` : Prints request history.   
`(5) Side History Tab` : This tab allows you to check a larger amount of history than the request history list in `(4)`, which can be opened and closed.

</blockquote>

[__SOURCE](0-intro/5-caution/README.md)
## 0.5 Caution

{% hint style="warning" %}

This section outlines critical precautions that may cause serious errors in the robot controller.

Please ensure you fully understand these items before using the API.

{% endhint %}


0.5.1. [Keep-Alive vs Close connection](./1-http-connection.md)

[__SOURCE](0-intro/5-caution/1-http-connection.md)
#### 0.5.1. Keep-Alive vs Close connection

{% hint style="warning" %}

For robot controllers, repeated API requests using the `close` connection type may lead to high CPU load, potentially causing the robot to halt unexpectedly.

If your application involves frequent API calls, please follow the instructions below and implement them using the **Keep-Alive** connection method.

{% endhint %}

<br>

###### 1-1. Comparing Two HTTP Connection Methods

<div style="max-width: fit-content">

| | Close | Keep-Alive |
|--| ----- | ----- |
|Recommended HTTP Version| HTTP/1.0 | HTTP/1.1 |
|Characteristics| Multiple Connections | Persistent Connection |

<img src="../../_assets/07_http_connection.png" style="max-height: 37vh;">

</div>

- The `close` connection type establishes and terminates a connection for every single request and response.<br>
  This process results in increased latency and resource usage, placing a heavy burden on both the server and the client.

- ${cont_model} uses HTTP/1.1, which defaults to Keep-Alive connections unless explicitly overridden.

- Please refer to the sample code below and make sure that frequently called APIs are implemented using Keep-Alive, not the close method.

<br>

###### 1-2. Example Code

- Switching between `close` and `keep-alive` connections is simple and can be done by modifying the request headers.

- Close connection
  <div style="max-width:fit-content">

	```python
	import requests
	import time

	BASE_URL = "http://192.168.10.150:8888"
	URI = "/project/robot/po_cur"
	URL = BASE_URL + URI
	headers = { "Connection": "close" }

	response = requests.get(URL, headers=headers)
	```
	</div>
- Keep-Alive
  <div style="max-width:fit-content">

	```python
	import requests
	import time

	BASE_URL = "http://192.168.10.150:8888"
	URI = "/project/robot/po_cur"
	URL = BASE_URL + URI

	# default connection is Keep-alive
	response = requests.get(URL)
	```
	</div>
- Packet Capture Comparison - Connection Header info <br>
	<img src="../../_assets/08_packet_compare.png" style="max-width: 80vw;"><br>
	Left) Keep-Alive, Right) Close

<br><br>

References
  1) [HTTP/1.1 persistent connection](https://datatracker.ietf.org/doc/html/rfc2616#section-8)

[__SOURCE](1-version/README.md)
# 1. version

- Check the current API version or robot controller system version.

[__SOURCE](1-version/1-get/README.md)
## 1.1 version/get

- Send a GET request for information about the current API version or robot controller system version.  
- Receive a response by setting the correct path-parameter and query-parameter for each API.  
[__SOURCE](1-version/1-get/1-api_ver.md)
#### 1.1.1 `api_ver`

##### Description

In rare cases, the schema version of your API may change the way it communicates with the controller or its data structures.  
This may cause problems with the client program, so confirmation through the corresponding function is required.  
If there is a change in the schema version for each API function, it will be notified through a separate notation on the description page.  

- `GET` : Optain the Open API version number

##### path-parameter

```python
GET /api_ver
```

##### response-body

- Open API version number
- The initial ${cont_model} Open API is a document written based on `version 5`.

##### Example

```python
request url:
GET /api_ver

response-body:
5
```

Python Script Example

```python
import requests

def get_api_ver() -> dict:
    base_url        = 'http://192.168.1.150:8888'
    path_parameter  = '/api_ver'
    response = requests.get(url = base_url + path_parameter)

    return response.json()

print(get_api_ver())
```
```sh
$python test.py
5
```

[__SOURCE](1-version/1-get/2-sysver.md)
#### 1.1.2 sysver

##### Description

- `GET` : Obtain the software version of the robot controller system.

##### path-parameter

```python
GET /versions/sysver
```

##### response-body

modules : Array of module version information
  - module version information :
    - `name` : module name
		|module name|description|
		|---:|:---|
		|com|robot controller|
		|tp|teaching pendant|
    - `ver` : version number
    - `build-date` : build date
    - `build-time` : build time
    - `commit-id` : Commit ID of source code

##### Example

```python
request url:
GET /versions/sysver

response-body:
{
    "modules" : [
        {
            "build-date": ...
            "build-time": ...
                 ...
            "ver": ...
        }
    ] 
}
```

Python Script Example

```python
import requests

def get_sysver() -> dict:
    base_url        = 'http://192.168.1.150:8888'
    path_parameter  = '/versions/sysver'
    response = requests.get(url = base_url + path_parameter)

    return response.json()

print(get_sysver())
```
```sh
$python test.py
{'modules': [{'build-date': 'Jan 00 2000', 'build-time': '00:00:00' ...
```

[__SOURCE](2-project/README.md)
# 2. project

- Reads condition settings, project information, and job file information.
- You can reload updated job files or delete specific job files.
[__SOURCE](2-project/1-get/README.md)
## 2.1 project/get

- Send a GET request for condition settings, project information, and job file information.
- Receive a response by setting the correct path-parameter and query-parameter for each API.
[__SOURCE](2-project/1-get/1-rgen.md)
#### 2.1.1 `rgen`

##### Description

- `GET` : Obtain remote general information in the controller.

##### path-parameter

```python
GET /project/rgen
```

##### response-body

###### 1) Mode
|key|value|type|description|
|:---|:---|:---|:---|
|`cur_mode`| `0` : manual <br> `1` : manual, system settings <br>`3` : auto, 1-cycle <br> `4` : auto, continue (cycle)|`int`|manual/auto mode|
|`enable_state`|`0` Byte(`LSB`) : Motor ON (0: On / 1: Off / 2: Busy) <br> `1` Byte : TP Enable (deadman) Switch (0: OFF / 1: ON)<br>`2` Byte : Machine Lock (0: OFF / 1: ON)<br>`3` Byte : gun Lock (0: OFF / 1: ON)<br>`4` Byte : gun (0: OFF / 1: ON)|`int`||
|`is_playback`|`0` : Pause <br>`1` : play|`int`||
|`is_remote_mode`|`0`: False <br> `1`: True|`int`|Remote mode or not|
|`is_ext_start`|`0`: False <br> `1`: True|`int`|External start-up or not|
|`is_ext_prog_sel`|`0`: False <br> `1`: True|`int`|Whether to select an external program|

<br>

###### 2) current program counter
This is the point where the bar cursor on the teach pendant JOB panel is located in manual mode or automatic mode. This is the currently executing statement or the target location for editing.
|key|type|description|
|:---|:---|:---|
|`cur_prog_no`|`int`|current program number|
|`cur_step_no`|`int`|current step number|
|`cur_func_no`|`int`|current function number|

<br>

###### 3) moving program counter
This is the target step the robot is moving during playback.
|key|type|description|
|:---|:---|:---|
|`mov_prog_no`|`int`|moving program number|
|`mov_step_no`|`int`|moving step number|
|`mov_func_no`|`int`|moving function number|

<br>

###### 4) Speed
|key|type|description|
|:---|:---|:---|
|`spd_lev`|`int`|Manual mode jog speed level (1~8)|
|`manual_spd_max`|`int`|Manual mode maximum speed (mm/sec)|
|`auto_spd`|`int`|Auto mode playback speed (%)|
|`jog_inch_status`|`int`|jog inching state (0:OFF/ 1:ON)|
|`step_execute_unit_status`|`int`|StepFWD execution unit (run to)<br>0: Cmd <br>1: Step<br>2: End |
|`cont_path`|`int`|continuous motion mode (0~2)|

<br>

##### Example
Python Script Example

```python
import requests

def get_rgen() -> requests.Response:
    base_url = "http://192.168.1.150:8888"
	 # base_url = "http://127.0.0.1:8888" # hrspace
    path_parameter = "/project/rgen"

    response = requests.get(url=base_url + path_parameter)

    return response


print(get_rgen())
```
```sh
$python test.py
(200, {'_type': 'JObject', 'plc_mode': 4, 'safety_recovery_mode': 0, 'arcon_welder_0': 0, 'job_sub_state': 0, 'arcon_welder_1': -1, 'maintenance_status': 0, 'cur_mode': 0, 'cur_crd': 0, 'eid_last_err': 50033, 'eid_last_con_out': -1, 'is_manual_full_spd': 0, 'axis_ctrl': [1, 1, 
1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, ....
```

[__SOURCE](2-project/1-get/2-jobs_info.md)
#### 2.1.2 `jobs_info`

##### Description

- `GET` : Obtain information about job programs.

##### path-parameter

```python
GET /project/jobs_info
```

##### response-body

- [job file information](../../99-schema/jobs_info.md)

##### Example

<blockquote>

```python
request url:
GET /project/jobs_info

response-body:
{
    {
        "_type": "JObject",
        "fname": "0001.job",
        "job_comment": "",
        "n_step": 0,
        "n_aux_ax": 0,
        "n_total_ax": 6
    },
    {
        "_type": "JObject",
        "fname": "0002.job",
        "job_comment": "",
        "n_step": 9,
        "n_aux_ax": -1,
        "n_total_ax": -1
    },
    {
        "_type": "JObject",
        "fname": "0003.job",
        "job_comment": "",
        "n_step": 0,
        "n_aux_ax": -1,
        "n_total_ax": -1
    },
            ...
}
```
</blockquote>

Python Script Example

```python
# test.py
import requests

def get_jobs_info() -> dict:
    base_url       = "http://192.168.1.150:8888"
    path_parameter = "/project/jobs_info"

    response = requests.get(url=base_url + path_parameter).json()

    return response

print(get_jobs_info())
```
```sh
$python test.py
(200, [
	{'_type': 'JObject', 'fname': '0055.job', 'n_step': 1, 'n_total_ax': 6, 'job_comment': '', 'n_aux_ax': 0},  
	{'_type': 'JObject', 'fname': '0001.job', 'n_step': 2, 'n_total_ax': -1, 'job_comment': '', 'n_aux_ax': -1}, 
	{'_type': 'JObject', 'fname': '9999.job', 'n_step': 1, 'n_total_ax': 12, 'job_comment': '', 'n_aux_ax': 6},
	...
])
```

[__SOURCE](2-project/2-post/README.md)
## 2.2 project/post

- Send a POST request for condition settings, project information, and job file information.
- You must write the correct request-body for each API.

[__SOURCE](2-project/2-post/1-reload_updated_jobs.md)
#### 2.2.1 `reload_updated_jobs`

##### Description

- `POST` : Send a request to update working files.
- When transmitting a job file to the controller via FTP, a reload request must be made through the corresponding API for the transmitted job file to be reflected in memory.

##### path-parameter

```python
POST /project/reload_updated_jobs
```

##### request-body

```json
{}
```

##### Description

```python
request url:
POST /project/reload_updated_jobs

request-body: {}
```

Python Script Example

- Please refer to [here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200) for the response HTTP status code.
```python
# test.py
import requests 

def post_reload_updated_jobs() -> int:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/reload_updated_jobs'
    head           = {'Content-Type': 'application/json; charset=utf-8'}
    body           = {}

    response = requests.post(url = base_url + path_parameter, headers = head, json = body)

    return response.status_code

print(f"response: {post_reload_updated_jobs()}")
```
```sh
$python test.py
response: 200 
```

[__SOURCE](2-project/2-post/2-jobs-delete_job.md)
#### 2.2.2 `delete_job`

##### Description

- `POST` : Send a request to remove a working file.

##### path-parameter

```python
POST /project/jobs/delete_job
```

##### request-body

```json
{
    "fname": "0001.job"
}
```

##### Example

```json
request url:
POST /project/jobs/delete_job

request-body: 
{
    "fname": "0001.job"
}
```

Python Script Example

```python
# test.py
import requests 

def post_delete_job(file_name: str = "0001.job") -> int:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/jobs/delete_job'
    head           = {'Content-Type': 'application/json; charset=utf-8'}
    body           = {"fname": file_name}
 
    response = requests.post(url = base_url + path_parameter, headers = head, json = body)
 
    return response.status_code

print(f"response: {post_delete_job('0002.job')}")
```
```sh
$python test.py
response: 200 
```

[__SOURCE](3-control/README.md)
# 3. control

- Apply settings of the controller and process input/output values.
- It covers information on system input/output, digital input/output, condition settings, and user coordinate system.

<br>
[__SOURCE](3-control/1-get/README.md)
## 3.1 control/get

- Send a GET request for controller setting information and input/output values.
- Receive a response by setting the correct path-parameter and query-parameter for each API.
[__SOURCE](3-control/1-get/1-op_cnd.md)
#### 3.1.1 `op_cnd`

##### Description

- `GET` : Obtain the operation condition setting values.

##### path-parameter

```python
GET /project/control/op_cnd
```

##### response-body

- [Condition Setting parameter](../../99-schema/op_cnd.md)

<blockquote>

```json
{
    "_type": "CondGrp",
    "step_goback_max_spd": 200,
    "playback_mode": 1,        
    "step_go_func_ex": 1,      
    "robot_lock": 0,           
    "playback_spd_rate": 100,  
    "intp_base": 0,            
    "ucrd_num": 0,             
    "path_recov_confirm": 2,   
    "func_reexe_on_trace": 1,  
    "plc_mode": 1              
}
```
</blockquote>

Python Script Example

```python
# test.py
import requests

def get_operation_condition() -> dict:
    base_url       = "http://192.168.1.150:8888"
    path_parameter = "/project/control/op_cnd"

    response = requests.get(url=base_url + path_parameter).json()

    return response

print(get_operation_condition())
```
```sh
$python test.py
{'step_goback_max_spd': 130, 'playback_mode': 2, '_type': 'CondGrp', 'step_go_func_ex': 0, 'robot_lock': 1, 'playback_spd_rate': 80, 'intp_base': 1, 'ucrd_num': 19, 'path_recov_confirm': 0, 'func_reexe_on_trace': 2, 'plc_mode': 0}
```

[__SOURCE](3-control/1-get/2-ucss-ucs_nos.md)
#### 3.1.2 `ucss/ucs_nos`

##### Description

- `GET` : Obtains a list of user coordinate systems currently in use.
- Prints a list of user coordinate systems registered through `[F2: system] - 2: Control parameter - 6: Coordinate registration`.

##### path-parameter

```python
GET /project/control/ucss/ucs_nos
```

##### Example

```python
request url:
GET /project/control/ucss/ucs_nos

response-body:
{
    "_type" : "JObject",
    "val" : [1],
}
```

Python Script Example

```python
# test.py
import requests

def get_ucs_nos():
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/control/ucss/ucs_nos'
 
    response = requests.get(url = base_url + path_parameter)

    return response.json()

print(f"{get_ucs_nos()}")
```
```sh
$python test.py
[1, 2, 3]
```

[__SOURCE](3-control/2-post/README.md)
## 3.2 control/post

- Sends a POST request for the controller's setting information and input/output values.
- You must write the correct request-body for each API.
[__SOURCE](3-control/3-put/README.md)
## 3.3 control/put

- Sends a PUT request for the controller's setting information and input/output values.
- You must write the correct request-body for each API.
[__SOURCE](3-control/3-put/1-op_cnd.md)
#### 3.3.1 `op_cnd`

##### Description

- `PUT` : Change the robot's condition setting values.
- If you open the `condition setting window(cond.set)` in TP and request the corresponding method,  
you must close and reopen the window for the value to be reflected.

##### path-parameter

```python
PUT /project/control/op_cnd
```

##### request-body

- [Condition Setting parameter](../../99-schema/op_cnd.md)


##### Example

```python
request url:
PUT /project/control/op_cnd

request-body:
{
    "playback_mode": 1,
    "step_goback_max_spd": 130,
    "ucrd_num": 2
}
```

Python Script Example

```python
# test.py
import requests 

def put_op_cnd() -> int:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/control/op_cnd'
    head           = {'Content-Type': 'application/json; charset=utf-8'}
    body           = { 
                          "playback_mode": 1,
                          "step_goback_max_spd": 130,
                          "ucrd_num": 2
                     }

    response = requests.put(url = base_url + path_parameter, headers = head,  json = body)
    return response.status_code

print(f"response: {put_op_cnd()}")
```
```sh
$python test.py
response: 200 
```

[__SOURCE](4-robot/README.md)
# 4. robot

- You can check remote control and monitoring of robot and tool data.
- It covers motor on/off, robot posture, tools, jog coordinate system, etc.

[__SOURCE](4-robot/1-get/README.md)
## 4.1 robot/get

[__SOURCE](4-robot/1-get/1-motor_on_state.md)
#### 4.1.1 `motor_on_state`

##### Description

`motor_on_state`

- `GET` : Obtain the motor on status.

##### path-parameter

```python
GET /project/robot/motor_on_state
```

##### response-body

- val :
  - `0` : on
  - `1` : off
  - `2` : busy (Transitioning state)

##### Example
```python
request url:
GET /project/robot/motor_on_state

response-body:
{
    "_type" : "JObject",
    "val" : 1
}
```

Python Script Example

```python
# test.py
import requests

def get_motor_on_state() -> dict:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/robot/motor_on_state'

    response = requests.get(url = base_url + path_parameter).json()

    return response

print(f"Motor On status: {get_motor_on_state()['val']}")
```
```sh
$python test.py
Motor On status: 1
```

[__SOURCE](4-robot/1-get/2-po_cur.md)
#### 4.1.2 `po_cur`

##### Description

- `GET` : Get the pose the robot is currently taking.

##### path-parameter

```python
GET /project/robot/po_cur
```

##### query-parameter

- `task_no` : task number (0~7).
  - unspecified : Applied as task 0.
  - &gt;=0 : If mechinfo is not specified, the current mechinfo of the task is applied.
- `crd` :  
  - unspecified : Obtain all tcp, axis, and encoder.
  - <0 : Follows the current recording coordinate system.
  - &gt;=0 : [coordinate system](../../99-schema/crdsys.md)
- `ucrd_no` : User coordinate system number (Specified only when crd is user.)
- `mechinfo` : [Mechanism information](../../99-schema/mechinfo.md)

##### response-body

- [Pose information](../../99-schema/pose.md)


##### Example

Example of a system with 6 robot axes (j1~j6) + 1 driving axis (j7) + 2 positioner axes (j8, j9).

- Obtain only the base coordinates of the robot

```python
request url:
GET /project/robot/po_cur?crd=0&mechinfo=1

response-body:
{
	"nsync" : 0,
	"_type" : "Pose",
	"rx" : 0.000000,
	"x" : 1782.000000,
	"ry" : 90.000000,
	"y" : 0.000000,
	"rz" : 0.000000,
	"z" : 1938.000000,
	"mechinfo" : 1,
	"crd" : "base"
}
```

- Obtaining axis coordinates of all axes

```python
request url:
GET /project/robot/po_cur?crd=2&mechinfo=-1

response-body:
{
	"nsync" : 0,
	"_type" : "Pose",
	"mechinfo" : 65535,
	"j9" : 0.000000,
	"crd" : "joint",
	"j1" : 0.000000,
	"j2" : 90.000000,
	"j3" : 0.000000,
	"j4" : 0.000000,
	"j5" : 0.000000,
	"j6" : 0.000000,
	"j7" : 0.000000,
	"j8" : 0.000000
}
```

- Obtain the axis coordinates of the positioner 2 axis (i.e. mechanism M2)

```python
request url:
GET /project/robot/po_cur?crd=2&mechinfo=2

response-body:
{
    "nsync": 0,
    "_type": "Pose",
    "rx": 0.000000,
    "x": 0.000000,
    "ry": 0.000000,
    "y": 0.000000,
    "rz": 0.000000,
    "z": 0.000000,
    "mechinfo": 2,
    "crd": "joint",
    "j1": -0.690000,
    "j2": 84.448000,
    "j3": 22.304000,
    "j4": 0.000000,
    "j5": 0.000000,
    "j6": 0.000000
}
```

Python Script Example

```python
# test.py
import requests

def get_base_coordinate() -> dict:
    base_url        = 'http://192.168.1.150:8888'
    path_parameter  = '/project/robot/po_cur'
    query_parameter = {'crd': 0, 'mechinfo': 1}

    response = requests.get(url = base_url + path_parameter, params = query_parameter).json()

    return response

print(get_base_coordinate())
```
```sh
$python test.py
{'nsync': 0, '_type': 'Pose', 'rx': 0.0, 'x': 1067.366, 'ry': 73.248, 'y': -12.859, 'rz': -0.69, 'z': 1609.909, 'mechinfo': 1, 'crd': 'base', 'j1': 0.0, 'j2': 0.0, 'j3': 0.0, 'j4': 0.0, 'j5': 0.0, 'j6': 0.0}
```

[__SOURCE](4-robot/1-get/3-cur_tool_data.md)
#### 4.1.3 `cur_tool_data`

##### Description

- `GET` : Obtaining the robot's current tool data.

##### path-parameter

```python
GET /project/robot/cur_tool_data
```

##### response-body

- val : [Tool Data](../../99-schema/tool_data.md)

##### Example

```python
request url:
GET /project/robot/cur_tool_data

response-body:
{
    "_type": "Tool",
    "x": 0.000000,
    "rx": 0.000000,
    "y": 0.000000,
    "ry": 0.000000,
    "z": 0.000000,
    "rz": 0.000000,
    "cy": 0.000000,
    "mass": 20.000000,
    "cx": 100.000000,
    "cz": 65.000000,
    "ixx": 0.059000,
    "iyy": 0.061000,
    "izz": 0.075000,
    "mass_esti": 20.000000,
}
```

Python Script Example

```python
# test.py
import requests

def get_cur_tool_data() -> dict:
    base_url        = 'http://192.168.1.150:8888'
    path_parameter  = '/project/robot/cur_tool_data'

    response = requests.get(url = base_url + path_parameter).json()

    return response

print(get_cur_tool_data())
```
```sh
$python test.py
{'_type': 'Tool', 'x': 0.0, 'rx': 0.0, 'y': 0.0, 'ry': 0.0, 'z': 0.0, 'rz': 0.0, 'cy': 0.0, 'mass': 20.0, 'cx': 100.0, 'cz': 65.0, 'ixx': 0.059, 'iyy': 0.061, 'izz': 0.075, 'bias_0': 0.0, 'bias_1': 0.0, 'bias_2': 0.0, 'mass_esti': 20.0, 'bias_3': 0.0, 'bias_4': 0.0, 'bias_5': 0.0}
```

[__SOURCE](4-robot/1-get/4-tools.md)
#### 4.1.4 `tools`

##### Description

- `GET` : Get all tool information for the robot. Only tools that exist among tools from T0 to T31 are obtained.

##### path-parameter

```python
GET /project/robot/tools
```

##### response-body

- t_0 : [Tool data](../../99-schema/tool_data.md)
- t_1 : Tool data
- t_2 : Tool data  
...
- t_31 : Tool data

##### Example

An example of a system in which only tool 0 and tool 31 exist.

```python
request url:
GET /project/robot/tools

response-body:
{
  "_type" : "Tools",
	"t_0" : { ... },
	"t_1" : { ... },
	 ...
}
```

Python Script Example

```python
# test.py
import requests

def get_tools_data() -> dict:
    base_url        = 'http://192.168.1.150:8888'
    path_parameter  = '/project/robot/tools'

    response = requests.get(url = base_url + path_parameter).json()

    return response

print(get_tools_data())
```
```sh
$python test.py
{'_type': 'Tools', 't_31': {'_type': 'Tool', 'rx': 0.0, 'x': 0.0, 'ry': 0.0, 'y': 0.0, 'rz': 0.0, 'z': 0.0, 'mass': 20.0, 'cx': 100.0, 'cy': 0.0, 'cz': 65.0, 'ixx': 0.059, 'iyy': 0.061, 'izz': 0.075, 'bias_0': 0.0, 'bias_1': 0.0, 'mass_esti': 20.0, 'bias_2': 0.0, 'bias_3': 0.0, 'bias_4': 0.0, 'bias_5': 0.0}, 't_0': {'_type': 'Tool', 'rx': 0.0, 'x': 0.0, 'ry': 0.0, 'y': 0.0, 'rz': 0.0, 'z': 0.0, 'mass': 20.0, 'cx': 100.0, 'cy': 0.0, 'cz': 65.0, 'ixx': 0.059, 'iyy': 0.061, 'izz': 0.075, 'bias_0': 0.0, 'bias_1': 0.0, 'mass_esti': 20.0, 'bias_2': 0.0, 'bias_3': 0.0, 'bias_4': 0.0, 'bias_5': 0.0, 'load_rate': {'_type': 'JObject', 'high_load_mode': -11, 'moment_rate': 0, 'inertia_rate': 0, 'mass_rate': 0}}, 't_1': {'_type': 'Tool', 'rx': 0.0, 'x': 0.0, 'ry': 0.0, 'y': 0.0, 'rz': 0.0, 'z': 0.0, 'mass': 20.0, 'cx': 100.0, 'cy': 0.0, 'cz': 65.0, 'ixx': 0.059, 'iyy': 0.061, 'izz': 0.075, 'bias_0': 0.0, 'bias_1': 0.0, 'mass_esti': 20.0, 'bias_2': 0.0, 'bias_3': 0.0, 'bias_4': 0.0, 'bias_5': 0.0}, 't_15': {'_type': 'Tool', 'rx': 0.0, 'x': 0.0, 'ry': 0.0, 'y': 0.0, 'rz': 0.0, 'z': 0.0, 'mass': 20.0, 'cx': 100.0, 'cy': 0.0, 'cz': 65.0, 'ixx': 0.059, 'iyy': 0.061, 'izz': 0.075, 'bias_0': 0.0, 'bias_1': 0.0, 'mass_esti': 20.0, 'bias_2': 0.0, 'bias_3': 0.0, 'bias_4': 0.0, 'bias_5': 0.0}}
```

[__SOURCE](4-robot/1-get/5-tools_t.md)
#### 4.1.5 `tools/t_{number}`

##### Description

- `GET` : This is a function that receives information on the settings of a specific tool.

##### path-parameter

```python
GET /project/robot/tools/t_{number}
```

##### response-body

- [Tool data](../../99-schema/tool_data.md)

##### Example

```python
request url:
GET /project/robot/tools/t_1

response-body:
{
  "_type" : "Tool",
	"x" : 0.0,
	"y" : 0.0,
	"z" : 0.0,
	"rx" : 0.0,
	"ry" : 0.0,
	"rz" : 0.0,
	 ...
}
```

Python Script Example

```python
# test.py
import requests

def get_tool1_data() -> dict:
    base_url        = 'http://192.168.1.150:8888'
    path_parameter  = '/project/robot/tools/t_1'

    response = requests.get(url = base_url + path_parameter).json()

    return response

print(get_tool1_data())
```
```sh
$python test.py
{'_type': 'Tool', 'rx': 0.0, 'x': 0.0, 'ry': 0.0, 'y': 0.0, 'rz': 0.0, 'z': 0.0, 'mass': 20.0, 'cx': 100.0, 'cy': 0.0, 'cz': 65.0, 'ixx': 0.059, 'iyy': 0.061, 'izz': 0.075, 'bias_0': 0.0, 'bias_1': 0.0, 'mass_esti': 20.0, 'bias_2': 0.0, 'bias_3': 0.0, 'bias_4': 0.0, 'bias_5': 0.0}
```

[__SOURCE](4-robot/1-get/6-emergency_stop.md)
#### 4.1.6 `emergency_stop`

##### Description

- `GET` : Retrieves information about the state of the emergency stop button being pressed.  
-  When an emergency stop is requested via the API, the controller returns a value of 1 at the moment it receives the API request.   

##### path-parameter

```python
GET /project/robot/emergency_stop
```

##### response-body

- 0: emergency button released
- 1: emergency button pressed 

##### Example

```python
request url:
GET /project/robot/tools/t_1

response-body:
{
    "val": 0,
}
```

Python Script Example

```python
# test.py
import requests

def get_emergency_stop() -> Optional[dict]:
    base_url = "http://192.168.1.150:8888"
    path_parameter = "/project/robot/emergency_stop"
    head = {"Content-Type": "application/json; charset=utf-8"}

    try:
        response = requests.get(url=base_url + path_parameter, headers=head)
        return response.json()
    except requests.exceptions.RequestException as e:
        print(f"Error in get_emg_state: {e}")
        return None

print(f"{get_emergency_stop()}")
```
```sh
$python test.py
{'_type': 'JObject', 'val': 0}
```

[__SOURCE](4-robot/1-get/7-joint_traject_buf_avail.md)
#### 4.1.7 `joint_traject_buf_avail`

##### Description
- Supported Version : `60.32-00` &uparrow;
- `GET` : Returns the available size of the trajectory buffer.
- When requesting trajectories consecutively, you must use this function to ensure that the size of each trajectory request does not exceed the available buffer space.

##### path-parameter

<div style="width: fit-content;">

```python
GET /project/robot/trajectory/joint_traject_buf_avail
```

##### response-body

- val: Number of available buffer slots (maximum: 2048)

##### status code
  - 200 : Request succeeded
  - 403 : Request failed
    - Returned when calling an unsupported API

##### Example

```python
request url:
GET /project/robot/trajectory/joint_traject_buf_avail

response-body:
{
    "val": 2048,
}
```
</div>

Python Script Example

<div style="width: fit-content;">

```python
# test.py
import requests


def get_jt_buff_avail_num(base_url: str, session: requests.Session):
    uri = f"{base_url}/project/robot/trajectory/joint_traject_buf_avail"
    try:
        ret = session.get(url=uri)
        ret.raise_for_status()
        return ret.json()
    except Exception as e:
        print(f"[ERROR] {e}")
        return None


if __name__ == "__main__":
    base_url = "http://192.168.1.150:8888"

    with requests.Session() as session:
        ret = get_jt_buff_avail_num(base_url, session)
        print(ret)
```
```sh
$python test.py
{'val': 2048}
```
</div>

[__SOURCE](4-robot/1-get/8-joint_states.md)
#### 4.1.8 `joint_states`

##### Description
- Supported version: `70.00-00` ↑
- `GET`: Retrieves the robot's current joint states.
- Returns **joint angle (position, °), velocity, and torque (effort)** information for each joint.  
  You can query all axes or selectively query a specified range of axes.

##### path-parameter

<div style="width: fit-content;">

```python
GET /project/robot/joints/joint_states
````

</div>

##### query-parameter

* * If no parameters are specified, all joints are queried.
* jno_start (optional)

  * Joint index to start querying from (1-based)
* jno_n (optional)

  * Number of joints to query

##### response

1. status code

   * 200 : OK
   * 400 : Bad Request

     * Query parameter validation failed
   * 403 : Forbidden
   * 404 : Not Found

2. response-body

   * position : Joint angle array (deg)
   * velocity : Joint velocity array
   * effort : Joint torque array (Nm)

        <div style="width: fit-content;">

     ```json
     {
     	"position": [0.0, 10.5, -20.3, 45.0, 0.0, 30.0],
     	"velocity": [0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
     	"effort": [1.2, 1.0, 0.8, 0.5, 0.3, 0.2]
     }
     ```

        </div>

##### Usage Example

<div style="max-width: 60vw;">

```python
request url:
GET /project/robot/joints/joint_states?jno_start=1&jno_n=6

response-body:
{
    "position": [0.0, 10.5, -20.3, 45.0, 0.0, 30.0],
    "velocity": [0.0, 0.0, 0.0, 0.0, 0.0, 0.0],
    "effort": [1.2, 1.0, 0.8, 0.5, 0.3, 0.2]
}
```

Python Script Example

```python
# test.py
import requests

def get_joint_states() -> requests.Response:
    base_url = "http://192.168.1.150:8888"
    # base_url = "http://127.0.0.1:8888"  # hrspace
    path = "/project/robot/joints/joint_states"
    query = {"jno_start": 1, "jno_n": 6}

    res = requests.get(url=base_url + path, params=query)

    print(res.json())

    return res


get_joint_states()


```

```sh
$python test.py
{'_type': 'JObject', 'position': [0.949533, 90.949655, 0.949155, 0.948415, -89.050195, 0.948001], 'effort': [0.0, 93.988759, 93.925036, 0.179785, -5.312434, 0.102171], 'velocity': [-0.0, -0.0
, 0.0, 0.0, -0.0, 0.0]}
```

</div>

[__SOURCE](4-robot/1-get/9-joint_traject_agility_info.md)
#### 4.1.9 `joint_traject_agility_info`

##### Description

* Supported version : `70.06-00` ↑ (planned)
* `GET` : Retrieves the agility mode activation status and the operating frequency currently configured in the controller.


##### path-parameter

```python
GET /project/robot/trajectory/joint_traject_agility_info
```

##### query-parameter

* None

##### response

1. status code
* 200 : OK
* 400 : Bad Request
* 403 : Forbidden
* 404 : Not Found

2. response-body
* `agility_mode` : Agility mode activation status (boolean)
* `agility_freq` : Agility mode operating frequency (integer, Hz)

    <div style="width: fit-content;">

    ```json
    {
        "agility_mode": false,
        "agility_freq": 30
    }
    ```
    </div>

<div style="width: fit-content;">

##### Example

```python
request url:
GET /project/robot/trajectory/joint_traject_agility_info

response-body:
{
    "agility_mode": false,
    "agility_freq": 30
}

```

Python Script Example


```python
# test.py
import requests

def get_joint_traject_agility_info() -> requests.Response:
    base_url = "http://192.168.1.150:8888"
    # base_url = "http://127.0.0.1:8888"  # hrspace
    path = "/project/robot/trajectory/joint_traject_agility_info"

    res = requests.get(url=base_url + path)

    print(res.json())

    return res


get_joint_traject_agility_info()

```

```sh
$ python test.py
{'agility_mode': False, 'agility_freq': 30}
```

</div>

[__SOURCE](4-robot/1-get/10-joint_traject_mode.md)
#### 4.1.10 `joint_traject_mode`

##### Description

- Supported version: `70.06-00` ↑ (planned)
- `GET`: Returns whether external trajectory (online tracking) mode is active or being cleaned up.
- `mode` is `true` if any of the following applies:
  - External trajectory mode is active.
  - Agility mode bypass is enabled.
  - External trajectory mode clean-up is in progress.
- After [joint_traject_off](../2-post/10-joint_traject_off.md), wait until `mode` becomes `false` before starting the next trajectory sequence.
- [joint_traject_init](../2-post/7-joint_traject_init.md) does not clear the buffer while `mode` is `true`; check this API before initializing.

##### path-parameter

```text
GET /project/robot/trajectory/joint_traject_mode
```

##### query-parameter

- None

##### response

1. Status code: 200 OK, 400 Bad Request, 403 Forbidden, 404 Not Found
2. Response body: `mode` (boolean) - external trajectory mode is active or clean-up is in progress.

```json
{"mode": true}
```

{% hint style="warning" %}

With agility mode, the controller requires `0.5 seconds` of internal clean-up after motion ends. `mode` remains `true` during this period. Sending the next trajectory without waiting for `false` may cause unexpected errors.

{% endhint %}

##### Example

```text
GET /project/robot/trajectory/joint_traject_mode

response-body:
{"mode": true}
```

Python Script Example

```python
# test.py
import requests

base_url = "http://192.168.1.150:8888"
uri = f"{base_url}/project/robot/trajectory/joint_traject_mode"

try:
    response = requests.get(uri, timeout=5)
    response.raise_for_status()
    print(response.json())
except requests.exceptions.RequestException as e:
    print(f"[ERROR] {e}")
```

```sh
$ python test.py
{'mode': True}
```

[__SOURCE](4-robot/1-get/11-joint_traject_ready.md)
#### 4.1.11 `joint_traject_ready`

##### Description

- Supported version: `70.06-00` ↑ (planned)
- `GET`: Returns whether the controller is ready to accept external trajectory commands.
- `ready` is `true` only if **both** conditions hold:
  - The base task motion state is waiting for command output.
  - Program playback is not stopped (a Job is running in Auto Mode).
- If a trajectory command is sent while `ready` is `false`, the controller raises an "external command not ready" error and clears the internal buffer. Trajectory logging is also disabled automatically.

{% hint style="warning" %}

**`ready` is always `false` in power-saving mode.** Before using external trajectory commands, set **System > 2: Control Parameter > 1: Control Environment Setting > Power saving function** to **Disable**.

{% endhint %}

##### path-parameter

```text
GET /project/robot/trajectory/joint_traject_ready
```

##### query-parameter

- None

##### response

1. Status code: 200 OK, 400 Bad Request, 403 Forbidden, 404 Not Found
2. Response body: `ready` (boolean) - whether an external trajectory command can be started.

```json
{"ready": true}
```

##### Procedure

1. Set **System > 2: Control Parameter > 1: Control Environment Setting > Power saving function** to **Disable**.
2. Move the robot to a safe reference pose.
3. Add a waiting statement such as `wait di1` to the Job, then run the program in Auto Mode.
4. Check that this API returns `ready == true`.
5. Clear the buffer with [joint_traject_init](../2-post/7-joint_traject_init.md), then send trajectory points.
6. If `ready == false`, do not send points; check the power-saving setting, program playback and controller errors first.

{% hint style="info" %}

Calling a trajectory API when no program is running may cause [E01554](https://hr-alarms.web.app/#/${cont_model}/ko/E01554). Trajectories exceeding speed limits may cause [E159](https://hr-alarms.web.app/#/${cont_model}/ko/E159) and stop the robot.

{% endhint %}

##### Example

```text
GET /project/robot/trajectory/joint_traject_ready

response-body:
{"ready": true}
```

Python Script Example

```python
# test.py
import requests

base_url = "http://192.168.1.150:8888"
uri = f"{base_url}/project/robot/trajectory/joint_traject_ready"

try:
    response = requests.get(uri, timeout=5)
    response.raise_for_status()
    print(response.json())
except requests.exceptions.RequestException as e:
    print(f"[ERROR] {e}")
```

```sh
$ python test.py
{'ready': True}
```

[__SOURCE](4-robot/1-get/12-joint_traject_log.md)
#### 4.1.12 `joint_traject_log`

##### Description

- Supported version: `70.04-00` ↑
- `GET`: Returns whether joint trajectory logging is enabled.
- Use [POST joint_traject_log](../2-post/11-joint_traject_log.md) to enable or disable logging.
- If the controller rejects an external trajectory command because it is not ready, logging is disabled automatically. This API then returns `0`.

##### path-parameter

```text
GET /project/robot/trajectory/joint_traject_log
```

##### query-parameter

- None

##### response

1. Status code: 200 OK, 400 Bad Request, 403 Forbidden, 404 Not Found
2. Response body: `val` (integer) - `1` enabled, `0` disabled.

```json
{"val": 1}
```

##### Example

```text
GET /project/robot/trajectory/joint_traject_log

response-body:
{"val": 1}
```

Python Script Example

```python
# test.py
import requests


def get_joint_traject_log(base_url: str, session: requests.Session):
    uri = f"{base_url}/project/robot/trajectory/joint_traject_log"
    try:
        ret = session.get(url=uri)
        ret.raise_for_status()
        return ret.json()
    except requests.exceptions.RequestException as e:
        print(f"[ERROR] {e}")
        return None


if __name__ == "__main__":
    base_url = "http://192.168.1.150:8888"
    with requests.Session() as session:
        print(get_joint_traject_log(base_url, session))
```

```sh
$ python test.py
{'val': 1}
```

[__SOURCE](4-robot/2-post/README.md)
## 4.2 robot/post

[__SOURCE](4-robot/2-post/1-motor-on.md)
#### 4.2.1 `motor_on`

##### Description

- `POST` : Performs motor ON.
- The `motor_off` API has been deprecated and is no longer supported starting from `v60.30-00`.

##### path-parameter

```python
POST /project/robot/motor_on
```

##### request-body

```json
{}
```

##### response

1. status code

- 200 : OK
- 400 : Bad Request
  - The request body failed validation
- 403 : Forbidden
  - An API request was attempted while not in Remote Mode (effective from v60.30-09).
- 404 : Not Found


2. response-body

```json
{
    "_type": "JObject"
}
```

3. error code

- -38500 : API request rejected because the system is not in Remote Mode

##### Example

```python
POST /project/robot/motor_on

request-body:
{}
```

Python Script Example

```python
import requests

def post_motor_on() -> int:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/robot/motor_on'
    head           = {'Content-Type': 'application/json; charset=utf-8'}
    body           = {}

    response = requests.post(url = base_url + path_parameter, headers = head, json = body)
    return response.status_code

print(f"Motor-ON  response: {post_motor_on()}")
```
```sh
$python test.py
Motor-ON  response: 200
```

[__SOURCE](4-robot/2-post/2-start-stop.md)
#### 4.2.2 `start / stop`

##### Description

- `POST` : Performs robot start and robot stop.

##### path-parameter

```python
POST /project/robot/start
POST /project/robot/stop
```

##### request-body

```json
{}
```

##### response-body

1. status code

- 200 : OK
- 400 : Bad Request
   - The request body failed validation.
- 403 : Forbidden
    - A `start` request was attempted while not in Remote Mode (effective from v60.30-07).
- 404 : Not Found

2. response-body

```json
{
    "_type": "JObject"
}
```
3. error code

- -38500: API request rejected because the controller is not in Remote Mode

##### Example

```python
POST /project/robot/start or /project/robot/stop

request-body:
{}
```

Python Script Example

```python
import requests

def post_start() -> int:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/robot/start'
    head           = {'Content-Type': 'application/json; charset=utf-8'}
    body           = {}

    # Requires automatic mode and motor on settings
    response = requests.post(url = base_url + path_parameter, headers = head, json = body)
    return response.status_code

def post_stop() -> int:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/robot/stop'
    head           = {'Content-Type': 'application/json; charset=utf-8'}
    body           = {}

    response = requests.post(url = base_url + path_parameter, headers = head, json = body)
    return response.status_code

print(f"Start response: {post_start()}")
print(f"Stop  response: {post_stop()}")
```
```sh
$python test.py
Start response: 200
Stop  response: 200
```

[__SOURCE](4-robot/2-post/3-tool_no.md)
#### 4.2.3 `tool_no`

##### Description

- `POST` : Set the current tool number.

##### path-parameter

```python
POST /project/robot/tool_no
```

##### request-body

- `val` : Tool number
  - `robot tools` : `0` ~ `31`
  - `stationary tool` : `0` ~ `3`

##### response-body

```json
{
    "_type": "JObject"
}
```

##### Example

```json
POST /project/robot/tool_no

request-body
{
  "val": 1
}
```

Python Script Example

```python
import requests

def post_tool_no(x: int = 0) -> int:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/robot/tool_no'
    head           = {'Content-Type': 'application/json; charset=utf-8'}
    body           = {"val": x}

    response = requests.post(url = base_url + path_parameter, headers = head, json = body)
    return response.status_code

print(f"response: {post_tool_no(1)}")
```
```sh
$python test.py
response: 200
```

[__SOURCE](4-robot/2-post/4-crd_sys.md)
#### 4.2.4 `crd_sys`

##### Description

- `POST` : Set the current jog coordinate system.

##### path-parameter

```python
POST /project/robot/crd_sys
```

##### request-body

`val` selects the jog coordinate system.

| `val` | Jog coordinate system |
|:---:|:---|
| `-1` | Next coordinate system |
| `0` | Axis coordinate system |
| `1` | Cartesian coordinate system |
| `2` | User coordinate system |
| `3` | Tool coordinate system |

**For `val=2` (user coordinate system):** Set the coordinate system number in advance on the teach pendant under **Condition Setting → 9: Select user Coordinate System Designation**.

##### response-body

```json
{
  "_type": "JObject",
  "cur_crd": 2,
  "ucrd_no": 1
}
```


##### Example

This example assumes that user coordinate system 1 is selected on the teach pendant.

```json
POST /project/robot/crd_sys

request-body
{
  "val": 2
}
```

Python Script Example

```python
import requests

def post_crd_sys(x: int = 0) -> int:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/robot/crd_sys'
    head           = {'Content-Type': 'application/json; charset=utf-8'}
    body           = {"val": x}

    response = requests.post(url = base_url + path_parameter, headers = head, json = body)
    return response.status_code

print(f"response: {post_crd_sys(2)}")
```
```sh
$python test.py
response: 200
```

[__SOURCE](4-robot/2-post/5-emergency_stop.md)
#### 4.2.5 `emergency_stop`

- <b style="color:orange"> For versions prior to ***<u>60.30-00</u>***, refer to ***<u>[emergency_stop_test](./6-emergency_stop_test.md)</u>*** instead of emergency_stop. </b>  

##### Description

- Supported Version : `60.30-00` &uparrow;
- `POST` : Executes an emergency stop.  
- The same deceleration profile as pressing the emergency stop button is applied.  
- Due to network latency or request processing time, the API may respond slower than a physical button.  


##### path-parameter

```python
POST /project/robot/emergency_stop
```

##### request-body
```python 
{}
```

##### status code

- 200 : Request successful  
- 400 : Request failed (Emergency stop sequence execution failed)    

##### Example

```emergency_stop
POST /project/robot/emergency_stop

request-body
{}
```

Python Script Example

```python
import requests


def post_emergency_stop() -> int:
    base_url = "http://192.168.1.150:8888"
    path_parameter = "/project/robot/emergency_stop"
    head = {"Content-Type": "application/json; charset=utf-8"}
    body = {}

    response = requests.post(url=base_url + path_parameter, headers=head, json=body)

    return response.status_code


print(f"response: {post_emergency_stop()}")
```
```sh
$python test.py
response: 200
```

[__SOURCE](4-robot/2-post/6-emergency_stop_test.md)
#### 4.2.6 `emergency_stop_test`

- <b style="color:orange"> This API was used as the `emergency_stop` API up until version 60.28-00. </b>  

##### Description

- Supported version : `60.30-00` &uparrow;
- `POST` : Executes an emergency stop.  

##### path-parameter


<div style="max-width:fit-content">


```python
POST /project/robot/emergency_stop_test
```

</div>

##### request-body

  <div style="max-width:fit-content">

-  |key|type|contents|validation|
	|---|---|---|---|
	|`step_no`| int | Target step number for emergency stop, within the total step number of the current job | 1 ~ 999 |
	|`stop_at`| double | Set the percentage of the specified position to stop at | 1 ~ 100 |
	|`stop_at_corner`| int | 0: Normal stop, 1: Corner stop | 0 or 1 |
	|`category`| int | 0: Immediate stop, 1: Deceleration stop, 2: Pause | 0 or 1 or 2 |

- `0: Immediate stop`  
  &rightarrow; Same as when the controller turns off during robot playback. The motor turns off after stopping.  

    {% hint style="warning" %}
    Specification Change

    - V60.29-08 ~ V60.30-10: The immediate stop API can be called only at the target step.
    - V60.32-00 and later: The immediate stop API can be called at any step.

    {% endhint %}

- `1: Deceleration stop`  
	&rightarrow;  Acts as if the emergency stop button is pressed. The motor turns off after stopping.   
- `2: Pause`  
	&rightarrow;  Temporarily stops the robot motion. The motor does not turn off after stopping.  

</div>

##### status code

- 200 : Request successful    
- 400 : Request failed     
	- Request body failed validation    
- 403 : Request failed    
	- Requested an API that is not serviced  


##### Usage Example  

<div style="max-width:fit-content">

```emergency_stop_test
POST /project/robot/emergency_stop_test

request-body
{
  "step_no": 1,
  "stop_at": 50,
  "stop_at_corner": 0,
  "category": 1,
}
```

Python Script Example

```python
import requests


def emergency_stop_test() -> int:
    base_url = "http://192.168.1.150:8888"
    path_parameter = "/project/robot/emergency_stop_test"
    head = {"Content-Type": "application/json; charset=utf-8"}
    body = {
        "step_no": 2,
        "stop_at": 20,
        "stop_at_corner": 0,
        "category": 1,
    }

    response = requests.post(url=base_url + path_parameter, headers=head, json=body)

    return response.status_code


print(f"response: {emergency_stop_test()}")
```
```sh
$python test.py
response: 200
```

</div>

[__SOURCE](4-robot/2-post/7-joint_traject_init.md)
#### 4.2.7 `joint_traject_init`

##### Description

- Supported version : `60.32-00` &uparrow;
- `POST` : Initializes the trajectory buffer.
- Before requesting a new trajectory while the robot is stopped, the previously stored trajectory must be cleared by the user.
- ex)
  - request traj1 → error occurs during motion → buffer must be cleared using `joint_traject_init` → request traj2 <br>
  : If the trajectory data from the time of the error remains in the buffer, requesting traj2 without clearing the buffer may result in another error.
- If this api is called while a trajectory is being executed via the [joint_traject_insert_points](./8-joint_traject_insert_points.md) API, the buffer will be updated immediately.
  - Removing previously stored trajectory points from the buffer may cause the robot to stop and trigger an error. Use with caution.

##### 70.06-00 ↑ Changes

Agility mode for joint_traject_insert_point has been added.

```json
{ "agility_mode": true, "agility_freq": 30 }
```

<div style="width: fit-content;">


| Parameter | Description |
| --------- | ----------- |
| `agility_mode` | A mode that significantly improves the initial control response speed of the robot to reach the target command. |
| `agility_freq` | Specifies the operating bandwidth frequency of the agility mode. Higher frequency values result in faster robot response and increased agility. |


If agility-related parameters are omitted or requested with an empty object ({}), agility mode is automatically deactivated (false).

{% hint style="info" %}

`Note on Vibration and Noise`: Setting a higher frequency value drastically sharpens the control system's responsiveness. However, depending on the robot's mechanical rigidity and environmental conditions, it may induce high-frequency noise or system vibration.

`Safe Operation Tip`: For system stability during initial setup, begin within a lower frequency bandwidth. Monitor the robot's behavior and noise level, then gradually increase the frequency to find the optimal control point.

{% endhint %}

</div>

{% hint style="info" %}

From `70.06-00` onward, buffer initialization only takes place when external trajectory mode is not active. If [joint_traject_mode](../1-get/10-joint_traject_mode.md) is `true`, `joint_traject_init` returns 200 without clearing the buffer or changing mode settings. Check `mode == false` before initialization.

{% endhint %}

##### path-parameter

<div style="width: fit-content;">

```python
POST /project/robot/trajectory/joint_traject_init
```
</div>

##### request-body

<div style="width: fit-content;">

Normal Mode
```json
{}
```

Properties from `70.06-00`

Agility Mode
```json
{"agility_mode": true, "agility_freq": 30}
```

Trajectory Mode with Force Control (planned for `70.06-00` and later)

```json
{"fctrl_mode": true}
```

</div>


<div style="width: fit-content;">

| Parameter | Attribute | Type | Default | Description & Constraints |
| --------- |------------ | -------- | -------- | -------- |
| agility_mode | Optional|boolean|false|Returns a 400 Bad Request error if an invalid type (e.g., string) is assigned.|
| agility_freq | Optional|integer|20|Automatically applied as the default frequency if omitted. Returns a 400 Bad Request error if it falls outside the controller's physical allowance range (0 ~ 500) or if an invalid type is assigned.|
| `fctrl_mode` | Optional | boolean | `false` | Set to `true` to select trajectory mode with force control. Set to `false` or omit it to select normal trajectory mode. When initialization is performed, a non-boolean value such as a string returns 400 Bad Request. |

`fctrl_mode` selects the trajectory mode; initialization alone does not start force control. Force control must be configured on the controller and requires a license (see 4.2.13 `fctrl_run`).

</div>

##### status code

- 200 : Request succeeded
- 400 : Bad Request
  - v70.06-00↑ : `err_msg` - Returns error description details.
  - Initialization fails with a negative internal error code.
- 403 : Request failed
  - Returned when calling an unsupported API

##### Example

<div style="width: fit-content;">

```joint_traject_init
POST /project/robot/trajectory/joint_traject_init

request-body
ex1)
{}

ex2) V70.06-00 &uparrow;
{"agility_mode": true, "agility_freq": 30}

response-body
{'_type': 'JObject'}
```

Python Script Example
```python
# test.py

from typing import Union
import requests


def post_init_trajectories(
base_url: str, session: requests.Session
) -> Union[requests.Response, None]:
    uri = f"{base_url}/project/robot/trajectory/joint_traject_init"
    headers = {"Content-Type": "application/json; charset=utf-8"}

    try:
        response = session.post(url=uri, headers=headers, json={})
        response.raise_for_status()
        print(f"[INFO] Initialization successful: status={response.status_code}")
        return response
    except requests.exceptions.RequestException as e:
        print(f"[ERROR] Failed to initialize trajectory buffer: {e}")
        return None


def main():
    base_url = "http://192.168.1.150:8888"
    with requests.Session() as session:
        response = post_init_trajectories(base_url, session)


if __name__ == "__main__":
    main()
```
```sh
$python test.py
[INFO] Initialization successful: status=200
```
</div>

[__SOURCE](4-robot/2-post/8-joint_traject_insert_points.md)
#### 4.2.8 `joint_traject_insert_points`

##### Description

- Supported version : `60.32-00` &uparrow;
- `POST` : Sends a trajectory composed of multiple points to the robot controller.
  - Multiple joint trajectory points are stored in the controller's internal buffer and reflected in the robot's motion.

---

##### Caution

1. This API is functional only while the program is in a <u>running state</u>.
   - ex) The API only works when the program is being played back in automatic mode.
   - If the request is made without satisfying this condition, the system will return the error.  
	 "[\[E01554\] Not executable state for external command move](https://hr-alarms.web.app/#/${cont_model}/en/E01554)"

2. The maximum number of trajectory points that can be POSTed at once is **<u>2048</u>**.
   - The buffer for storing trajectory points has a maximum size of **<u>2048</u>**.

3. The requested trajectory points are not discarded until they are reflected in the motion, and the robot continues to move until it reaches the corresponding positions.
   - The trajectory in the buffer remains intact until motion execution, unless it is explicitly cleared by the [joint_traject_init](./7-joint_traject_init.md) api.

4. Depending on the trajectory, an "[\[E159\] axis speed limit value exceeded](https://hr-alarms.web.app/#/${cont_model}/en/E159)" error may occur. If this error occurs, the robot will stop.

5. This API handles trajectories that consist of **<u>two or more points</u>**.

6. When using additional axes, please pay attention to the **<u>units of the axis coordinate values</u>**.

---

##### path-parameter

<div style="width: fit-content;">

```joint_traject_insert_points
POST /project/robot/trajectory/joint_traject_insert_points
```
</div>

##### request-body

<div style="width: fit-content;">

- 	|               Key |       Type      | Description                          | Remarks                                           |
	| ----------------: | :-----------: | --------------------------- | -------------------------------------------- |
	|     `joint_names` | array(string) | List of joint names for the trajectory          | e.g., for a 6-axis robot: "j1" to "j6", **order must be exact** |
	|          `points` |     object({})    | List of trajectory points to execute      | 	Keys: "point_n", where n starts from 1. **at least 2 points are required**   |
	|       `positions` | array(double) | Target positions for each joint expressed in radians,<br>for **additional axes, be mindful of the coordinate unit**)| Positions must be specified according to the current number of joints. |
	| `time_from_start` |     number    | Start time of the point (in seconds) | Must be **<u>0.0</u>** or **<u>greater</u>**, and greater than the previous point. |


</div>

- ```
	{
		"joint_names": ["j1", "j2", "j3", "j4", "j5", "j6"],
		"points": {
			"point_1": {
					"positions": [0, 1.570796, 0.0, 0.0, 0.0, 0.0],
					"time_from_start": 0.0
			},
			"point_2": {
					"positions": [0.049999, 1.570796, 0.0, 0.0, 0.0, 0.0],
					"time_from_start": 0.4
			}
		}
	}

  ```

##### status code

- 200 : Request succeeded
- 403 : Request failed
  - Returned when calling an unsupported API

##### error code (response 403)

<div style="width: fit-content;">

- 	| error code     | Error constant name     | Description                                           |
	| ---------- | --------------------------- | ----------------------------------------------------- |
	| `-2`       | `ERR_MISSING_JOINT_NAMES`   | If the joint_names field is missing |
	| `-3`       | `ERR_INVALID_JOINT_NAMES`   | If the joint_name format is invalid (e.g., "x1"), the number of requested joints does not match<br>the robot's current number of joints, or the joint names are in the wrong order.<br>(e.g., ["j1", "j3", "j2", ..., "j6"]) |
	| `-4`       | `ERR_MISSING_POINTS`        | If the points field is missing |
	| `-5`       | `ERR_INVALID_POINTS`        | If the value of points is not an object (i.e., not a Python dictionary), such as an integer or a string |
	| `-6`       | `ERR_TOO_FEW_POINTS`        | If the number of trajectory points is less than 2 |
	| `-7`       | `ERR_TOO_MANY_POINTS`       | If a trajectory is requested with more than the allowed 2048 points |
	| `-8`       | `ERR_POINTS_EXCEED_BUFFER`  | If a trajectory is requested with more points than the currently available buffer space |
	| `-9`      | `ERR_INVALID_POINT_OBJECT`  | If the value of point_n is not an object (i.e., not a Python dictionary, e.g., an integer or a string) |
	| `-10`      | `ERR_MISSING_POSITIONS`     | If the positions field is missing |
	| `-11`      | `ERR_INVALID_POSITIONS`     | If positions is not an array, contains non-numeric values, or its length does not match the number of joints |
	| `-12`      | `ERR_MISSING_TIME`          | If time_from_start field is missing        |
	| `-13`      | `ERR_INVALID_TIME`          | If time_from_start is not a number, is less than 0, or is smaller than the previous value while the robot is in motion |

</div>

##### Example

**Ex1. Requesting a trajectory while the robot is at rest**

<img src="../../_assets/09_online_trajectory_insert_points_single.png" style="max-height: 280px;">

1) When requesting a trajectory after the robot has stopped, use the [joint_traject_init](./7-joint_traject_init.md) api to clear the buffer that contains the previous trajectory.
2) Before requesting a trajectory, check whether the program is running and ensure there is available buffer.
3) Request a trajectory consisting of **at least two points**.
   - Set the `position of the starting point` (point_1) to the **current position** of the robot.
   - Set the `time_from_start of the starting point` (point_1) to **0.0**.
   - Subsequent points should be configured with positions and time_from_start values that are reachable from the previous point before being posted.
4) If the robot stops due to an error, restart by initializing with joint_traject_init, then proceed with steps 1 to 3.

<br>

**Ex2. Requesting a trajectory with discontinuous motion (includes stop time between trajectories)**

<img src="../../_assets/10_online_trajectory_insert_points_two.png" style="max-height: 240px;">

1) You must send traj1 and traj2 according to the conditions specified in Example 1.
2) Please note the following:
   - positions of P1 in traj2 must be equal to the positions of Pn in traj1.
   - time_from_start of P1 in traj2 must be 0.0.

<br>

**Ex3. Requesting a trajectory with continuous motion**

<img src="../../_assets/11_online_trajectory_insert_points_continuous.png" style="max-height: 350px;">

1) Send traj1 according to the conditions specified in Example 1.
2) While the robot is moving toward the position of Pn-1, you must send traj2 with attention to the following conditions.
   - Pn of traj1 and P1 of traj2 must be configured so that the robot can move between them smoothly and continuously.
     - The time_from_start of P1 in traj2 must be a cumulative value that is Δ (> 0) greater than the time_from_start of the last point Pn in traj1.
     - The position of P1 in traj2 must be reachable from Pn of traj1 within the time interval Δ.
   - If trajectories that cannot be followed continuously are requested in succession, an "[\[E159\] axis speed limit value exceeded](https://hr-alarms.web.app/#/${cont_model}/en/E159)" error may occur.

<div style="width: fit-content;">

<br>

##### Python Script Example

- Move the robot to its default pose (based on a 6-axis configuration, [0, 90, 0, 0, 0, 0])
- Create and `play` the following 0001.job in `automatic mode` to enter the program play state.
- 0001.job
	```job
	Hyundai Robot Job File; { version: 1.6, mech_type: "-1()", total_axis: -1, aux_axis: -1 }
	  > wait di1
		end
	```
- Run the test script (Example 3: Requesting two trajectories in continuous motion)

	```
	Condition 1)
	The `time_from_start` of `point_1` in `traj_2` must be a cumulative value that is Δ (> 0) greater than `point_2` in `traj_1`.

	Condition 2)
	The `positions` of `point_1` in `traj_2` must be reachable from `point_2` in `traj_1` within the time interval Δ.

	```

	```python
	import requests
	import time
	import math

	session = requests.Session()


	traj_2 = {
		"joint_names": ["j1", "j2", "j3", "j4", "j5", "j6"],
		"points": {
			"point_1": {
					"positions": [
						math.radians(2.89),
						math.radians(90),
						0,
						0,
						0,
						0,
					],
					"velocities": [0.0] * 6,
					"accelerations": [0.0] * 6,
					"time_from_start": 5.0,
			},
			"point_2": {
					"positions": [
						0,
						math.radians(90),
						0,
						0,
						0,
						0,
					],
					"velocities": [0.0] * 6,
					"accelerations": [0.0] * 6,
					"time_from_start": 7,
			},
		},
	}

	traj_1 = {
		"joint_names": ["j1", "j2", "j3", "j4", "j5", "j6"],
		"points": {
			"point_1": {
					"positions": [
						0,
						math.radians(90),
						0,
						0,
						0,
						0,
					],
					"velocities": [0.0] * 6,
					"accelerations": [0.0] * 6,
					"time_from_start": 0.0,
			},
			"point_2": {
					"positions": [
						math.radians(2.86),
						math.radians(90),
						0,
						0,
						0,
						0,
					],
					"velocities": [
						math.radians(5.73),
						0.0,
						0.0,
						0.0,
						0.0,
						0.0,
					],
					"accelerations": [0.0] * 6,
					"time_from_start": 3.0,
			},
		},
	}

	post_cnt = 0


	def is_prog_running(base_url: str) -> bool:
		uri = f"{base_url}/project/rgen"
		headers = {"Content-Type": "application/json; charset=utf-8"}

		try:
			ret = session.get(url=uri, headers=headers)
			return ret.json()["is_playback"]
		except Exception as e:
			print(f"Error in is_prog_running")
			return None


	def get_jt_buff_avail_num(base_url) -> int:
		uri = f"{base_url}/project/robot/trajectory/joint_traject_buf_avail"
		headers = {"Content-Type": "application/json; charset=utf-8"}

		try:
			ret = session.get(url=uri, headers=headers)
			return ret.json()["val"]
		except Exception as e:
			print(f"Error in get_jt_buff_avail_num: {e}")
			return None


	def post_trajectories(base_url: str, trajects: dict):
		global post_cnt
		uri = f"{base_url}/project/robot/trajectory/joint_traject_insert_points"
		headers = {"Content-Type": "application/json; charset=utf-8"}

		if is_prog_running(base_url) == False:
			print("Program is not running!")
			return None

		n_jt_buff_avail = get_jt_buff_avail_num(base_url)
		if n_jt_buff_avail <= 0:
			print("Current joint trajectory buffer is full.")
			return None

		try:
			start = time.time()
			ret = session.post(url=uri, headers=headers, json=trajects)
			end = time.time()
			elapsed_ms = (end - start) * 1000

			print(
					f"[{post_cnt}] elapsed_ms: {elapsed_ms:.3f} ms. available jt buff: {n_jt_buff_avail - 1}/2048"
			)
			post_cnt += 1

			print(ret, ret.json())

			ret.raise_for_status()
			return ret
		except Exception as e:
			print(f"Error in post_trajectories: {e}")
			return None


	def post_init_trajectories(base_url: str):
		uri = f"{base_url}/project/robot/trajectory/joint_traject_init"
		headers = {"Content-Type": "application/json; charset=utf-8"}

		try:
			ret = session.post(url=uri, headers=headers)
			ret.raise_for_status()
			return ret
		except Exception as e:
			print(f"Error in post_init_trajectories: {e}")
			return None


	if __name__ == "__main__":
		base_url = f"http://192.168.1.150:8888"

		while True:
			# Initialize the buffer when requesting a trajectory from a stopped state
			post_init_trajectories(base_url)

			# Post trajectories consecutively
			ret = post_trajectories(base_url, trajectories_go)
			time.sleep(1)
			ret = post_trajectories(base_url, trajectories_back)
			time.sleep(8)

	```

- ```sh
		$python test.py
		[0] elapsed_ms: 6.122 ms. available jt buff: 2047/2048
		<Response [200]> {'_type': 'JObject'}
		[1] elapsed_ms: 3.997 ms. available jt buff: 2046/2048
		<Response [200]> {'_type': 'JObject'}
		...
	```


</div>



[__SOURCE](4-robot/2-post/9-joint_traject_insert_point.md)
#### 4.2.9 `joint_traject_insert_point`

##### Description
- Supported version: `70.00-00` ↑
- `POST`: **Sequentially appends the next joint target point** for joint trajectory execution.
- By repeatedly calling this API, a continuous joint trajectory can be constructed.

---

##### Notes

Operating Condition: Program Must Be Running
* The API must only be called while the controller program is running.
* Normal example: Executing a `wait di1` statement in Auto Mode
* Resulting error: [E01554](https://hr-alarms.web.app/#/${cont_model}/ko/E01554) (External Command Operation Ready State Error)

Physical Condition: Comply with Speed and Torque Limits
* Commands exceeding the maximum speed and torque allowed by the system will cause an error.
* Basic error: [E159](https://hr-alarms.web.app/#/${cont_model}/ko/E159) (Axis Speed Limit Exceeded Error)

Cascading Alarms Triggered by Over-Torque Commands
* Reducer Over-Torque: [E249](https://hr-alarms.web.app/#/${cont_model}/ko/E249) · [E6402](https://hr-alarms.web.app/#/${cont_model}/ko/E6402) · [E6403](https://hr-alarms.web.app/#/${cont_model}/ko/E6403)
* Reducer Over-Current: [W153](https://hr-alarms.web.app/#/${cont_model}/ko/W153) · [W181](https://hr-alarms.web.app/#/${cont_model}/ko/W181) · [W182](https://hr-alarms.web.app/#/${cont_model}/ko/W153)
* Position Deviation Exceeded: [E2630](https://hr-alarms.web.app/#/${cont_model}/ko/E2630) · [E2636](https://hr-alarms.web.app/#/${cont_model}/ko/E2636) · [E2638](https://hr-alarms.web.app/#/${cont_model}/ko/E2638)

Note: The actual alarms displayed may vary depending on the axis configuration, payload, and operating conditions.

##### `70.06-00` ↑

- `agility mode` has been added to significantly improve the initial control response speed of the robot to reach the target command.
- For details on how to activate this mode, please refer to the [`joint_traject_init` API](../2-post/7-joint_traject_init.md).

{% hint style="warning" %}

When using agility mode, a `0.5 second` controller internal clean-up process is required `after a motion ends`.  
Unexpected controller errors may occur if a consecutive trajectory is sent immediately without observing this delay.

{% endhint %}

---

##### path-parameter

<div style="width: fit-content;">

```python
POST /project/robot/trajectory/joint_traject_insert_point
````

</div>

---

##### request-body

<div style="width: fit-content;">

```json
{
	"interval": 0.01,
	"time_from_start": 0.0,
	"look_ahead_time": 0.5,
	"point": [0.0, 10.0, -20.0, 30.0, 0.0, 15.0]
}
```

</div>

* interval

  * Time interval used when adding points incrementally
* time_from_start

  * Cumulative time from the start of the trajectory
* look_ahead_time

  * Look-ahead time for trajectory execution
* point

  * Array of target joint angles (deg)

---

##### response

1. status code

   * 200 : OK
   * 400 : Bad Request

     * Request body validation failed
   * 403 : Forbidden
   * 404 : Not Found

---

##### Usage Example

```python
request url:
POST /project/robot/trajectory/joint_traject_insert_point

request-body:
{
    "interval": 0.01,
    "time_from_start": 0.0,
    "look_ahead_time": 0.5,
    "point": [0.0, 10.0, -20.0, 30.0, 0.0, 15.0]
}
```

</div>

---

##### Python Script Example

###### Prerequisites

1. Move the robot to the reference pose.
   (Example - for a 6-axis robot: `[0, 90, 0, 0, -90, 0]`)
2. Insert the statement `wait di1` in the job.
3. Switch to auto mode and start program playback.
4. Run the test code below in that state.

<div style="width: fit-content;">

```python
# test.py
import time

import requests

BASE_URL = "http://192.168.1.150:8888"
# BASE_URL = "http://127.0.0.1:8888" # hrspace


def get_joint_positions(session):
    path = "/project/robot/joints/joint_states"
    params = {"jno_start": 1, "jno_n": 6}

    try:
        r = session.get(BASE_URL + path, params=params)
        return r.json().get("position")
    except Exception:
        return None


def insert_point(session, point, interval, look_ahead_time, time_from_start):
    path = "/project/robot/trajectory/joint_traject_insert_point"
    body = {
        "interval": interval,
        "look_ahead_time": look_ahead_time,
        "time_from_start": time_from_start,
        "point": point,
    }

    try:
        session.post(BASE_URL + path, json=body)
    except Exception as e:
        print(f"[ERROR] {e}")


def fmt6(arr):
    if arr is None:
        return None
    return [f"{v:.6f}" for v in arr]


def main():
    interval = 0.002
    look_ahead_time = 0.010

    points = [
        [0.02, 89.98, 0.0, 0.0, -90.0, 0.0],
        [0.04, 89.96, 0.0, 0.0, -90.0, 0.0],
        [0.06, 89.94, 0.0, 0.0, -90.0, 0.0],
        [0.08, 89.92, 0.0, 0.0, -90.0, 0.0],
        [0.10, 89.90, 0.0, 0.0, -90.0, 0.0],
    ]

    with requests.Session() as s:
        before = get_joint_positions(s)
        print("BEFORE: ", fmt6(before), end="\n\n")

        t = 0.0
        for i, p in enumerate(points, 1):
            t += interval
            insert_point(s, p, interval, look_ahead_time, t)
            print(f"[INSERT {i}] OK  t={t:.6f}s")
            time.sleep(0.001)

        time.sleep(0.05)

        after = get_joint_positions(s)
        print("\nAFTER:", fmt6(after))


if __name__ == "__main__":
    main()
```

```sh
$python test.py
BEFORE:  ['0.000000', '90.000000', '0.000000', '0.000000', '-90.000000', '0.000000']

[INSERT 1] OK  t=0.002000s
[INSERT 2] OK  t=0.004000s
[INSERT 3] OK  t=0.006000s
[INSERT 4] OK  t=0.008000s
[INSERT 5] OK  t=0.010000s

AFTER: ['0.072196', '89.928004', '0.000000', '-0.000574', '-90.000000', '-0.001393']
```

</div>

[__SOURCE](4-robot/2-post/10-joint_traject_off.md)
#### 4.2.10 `joint_traject_off`

##### Description

- Supported version: `70.06-00` ↑ (planned)
- `POST`: Requests termination of the active external trajectory (online tracking) mode.
- The request **initiates** termination; controller clean-up takes additional time. Confirm completion only when [joint_traject_mode](../1-get/10-joint_traject_mode.md) returns `false`.
- Sending another trajectory before termination completes may cause unexpected errors.

##### path-parameter

```text
POST /project/robot/trajectory/joint_traject_off
```

##### request-body

```json
{}
```

No input parameters.

##### response

1. Status code: 200 OK, 400 Bad Request, 403 Forbidden (unsupported API), 404 Not Found
2. Response body:

```json
{"_type": "JObject"}
```

##### Termination and recovery procedure

1. Request `joint_traject_off`.
2. Poll [joint_traject_mode](../1-get/10-joint_traject_mode.md) until `mode == false`.
3. When agility mode was used, allow at least `0.5 seconds` after motion ends for controller clean-up.
4. After an error stop, clear remaining buffered points with [joint_traject_init](./7-joint_traject_init.md) before sending another trajectory.
5. Recheck [joint_traject_ready](../1-get/11-joint_traject_ready.md) before resuming trajectory commands.

{% hint style="warning" %}

Agility mode requires `0.5 seconds` of controller clean-up after motion ends. Sending another trajectory immediately may cause unexpected errors.

{% endhint %}

##### Example

```text
POST /project/robot/trajectory/joint_traject_off

request-body:
{}

response-body:
{"_type": "JObject"}
```

Python Script Example

```python
# test.py
import requests

base_url = "http://192.168.1.150:8888"
uri = f"{base_url}/project/robot/trajectory/joint_traject_off"

try:
    response = requests.post(uri, json={}, timeout=5)
    response.raise_for_status()
    print(response.status_code, response.json())
except requests.exceptions.RequestException as e:
    print(f"[ERROR] {e}")
```

```sh
$ python test.py
200 {'_type': 'JObject'}
```

HTTP 200 only confirms that the termination request was accepted. Before sending another trajectory, check that [joint_traject_mode](../1-get/10-joint_traject_mode.md) reports `mode == false`.

[__SOURCE](4-robot/2-post/11-joint_traject_log.md)
#### 4.2.11 `joint_traject_log`

##### Description

- Supported version: `70.04-00` ↑
- `POST`: Enables or disables joint trajectory logging.
- When enabled, the controller logs trajectory ring-buffer operations (`RECV`, `WRTE`, `READ`, `INTP`, `SEND`, `EMPTY`), joint positions and buffer indices at each step.
- Check the current setting with [GET joint_traject_log](../1-get/12-joint_traject_log.md).
- This API is for trajectory debugging; continuous logging is not recommended.

##### path-parameter

```text
POST /project/robot/trajectory/joint_traject_log
```

##### request-body

```json
{"enable": true}
```

| Parameter | Attribute | Type | Default | Description and constraints |
| --------- | --------- | ---- | ------- | --------------------------- |
| `enable` | Required | boolean | false | `true` enables logging; `false` disables it. Missing or non-boolean values cause the request to fail. |

##### response

1. Status code: 200 OK; 400 Bad Request (missing or non-boolean `enable`); 403 Forbidden; 404 Not Found
2. Response body:

```json
{"_type": "JObject"}
```

{% hint style="info" %}

A failed request can return the same response body (`{"_type": "JObject"}`). Confirm the effective setting using `val` from [GET joint_traject_log](../1-get/12-joint_traject_log.md).

{% endhint %}

{% hint style="warning" %}

If the controller rejects an external trajectory command because it is not ready, logging is automatically disabled. Re-enable logging when restarting after an error if you need further logs.

{% endhint %}

##### Example

```text
POST /project/robot/trajectory/joint_traject_log

request-body:
{"enable": true}

response-body:
{"_type": "JObject"}
```

Python Script Example

```python
# test.py
import requests


def set_joint_traject_log(base_url: str, session: requests.Session, enable: bool):
    uri = f"{base_url}/project/robot/trajectory/joint_traject_log"
    try:
        response = session.post(url=uri, json={"enable": enable})
        response.raise_for_status()
        return response
    except requests.exceptions.RequestException as e:
        print(f"[ERROR] Failed to set trajectory log: {e}")
        return None


def main():
    base_url = "http://192.168.1.150:8888"
    uri = f"{base_url}/project/robot/trajectory/joint_traject_log"
    with requests.Session() as session:
        response = set_joint_traject_log(base_url, session, True)
        if response is None:
            return
        print(response.status_code, response.json())
        print(session.get(url=uri).json())  # Verify the effective setting


if __name__ == "__main__":
    main()
```

```sh
$ python test.py
200 {'_type': 'JObject'}
{'val': 1}
```

[__SOURCE](4-robot/2-post/12-joint_traject_reset_under_fctrl.md)
#### 4.2.12 `joint_traject_reset_under_fctrl`

##### Description

- Supported version : `70.06-00` ↑ (planned)
- `POST` : API that **resets the trajectory state required to re-run a trajectory** while in the mode where `fctrl_mode` of [joint_traject_init](./7-joint_traject_init.md) is `true`.
- The re-run procedure differs depending on the `fctrl_mode` value.

<div style="width: fit-content;">

| `fctrl_mode` | First run | Re-run |
| ----- | ------ | ------ |
| `false` | `joint_traject_init` | `joint_traject_init` |
| `true` | `joint_traject_init` | **`joint_traject_reset_under_fctrl`** |

</div>

- [joint_traject_init](./7-joint_traject_init.md) does not perform initialization while the trajectory mode is running ([joint_traject_mode](../1-get/10-joint_traject_mode.md) is `true`), so in `fctrl_mode : true` mode you must reset with this API.

##### Prerequisites

The force control function **does not operate on its own.** All of the following are required.

1. Controller force control **environment configuration**
2. Force control **license**
3. The mode entered by requesting [joint_traject_init](./7-joint_traject_init.md) with `fctrl_mode : true`

##### path-parameter

<div style="width: fit-content;">

```python
POST /project/robot/trajectory/joint_traject_reset_under_fctrl
```
</div>

##### request-body

<div style="width: fit-content;">

```
{} : no input parameters
```
</div>

##### response

1) status code
   - 200 : OK
   - 400 : Bad Request
   - 403 : Forbidden
     - When a request is made for an API that is not permitted or not serviced
   - 404 : Not Found

2) response-body

<div style="width: fit-content;">

```json
{ "_type": "JObject"}
```
</div>

{% hint style="warning" %}

- If called **while the trajectory is moving**, the trajectory points in the buffer are discarded, which may stop the robot and raise an error. Please call it after the previous trajectory has finished.
- Do not retry automatically on timeout; confirm whether the request was processed before re-running.

{% endhint %}

##### Usage example

<div style="width: fit-content;">

```joint_traject_reset_under_fctrl
POST /project/robot/trajectory/joint_traject_reset_under_fctrl

request-body
{}

response-body
{'_type': 'JObject'}
```

Python Script example

```python
# test.py
import requests

base_url = "http://192.168.1.150:8888"
uri = f"{base_url}/project/robot/trajectory/joint_traject_reset_under_fctrl"

try:
    response = requests.post(uri, json={}, timeout=5)
    response.raise_for_status()
    print(response.status_code, response.json())
except requests.exceptions.RequestException as e:
    print(f"[ERROR] {e}")
```
```sh
$ python test.py
200 {'_type': 'JObject'}
```

A 200 response means the trajectory state reset is complete and the next trajectory can be transmitted.
</div>

[__SOURCE](4-robot/2-post/13-fctrl_run.md)
#### 4.2.13 `fctrl_run`

##### Description

- Supported version : `70.06-00` ↑ (planned)
- `POST` : **Starts force control based motion** with the specified force control condition (`cnd`).
- Specify the force control condition number to use via `cnd` in the request body.
- The request only **instructs** the motion to start; it takes time until the internal processing of the controller is complete.
- Use [fctrl_stop](./15-fctrl_stop.md) to halt the force control motion, and [fctrl_control](./14-fctrl_control.md) to change only the condition while the motion is running.

##### Prerequisites

The force control function **does not operate on its own.** **All** of the following conditions must be satisfied before using this API.

<div style="width: fit-content;">

| Prerequisite | Details |
| ----- | ------ |
| Force control environment configuration | The force control related **environment configuration must be completed** on the controller. |
| Force control license | The **force control license must be registered** on the controller. |
| Force control trajectory mode | It must be the mode entered by requesting [joint_traject_init](./7-joint_traject_init.md) with `fctrl_mode : true`. |

</div>

{% hint style="danger" %}

If any one of the above conditions is not satisfied, the force control function will not operate.

- It does not operate **if the controller environment configuration is not done or the force control license is missing**.
- **This API cannot be used on its own** unless the mode has `fctrl_mode` of [joint_traject_init](./7-joint_traject_init.md) set to `true`.

{% endhint %}

##### path-parameter

<div style="width: fit-content;">

```python
POST /project/force_control/ctrl/run
```
</div>

##### request-body

<div style="width: fit-content;">

```json
{ "cnd": 1 }
```

| Parameter | Attribute | Type | Default | Description and constraints |
| ----- | ------ | ------ | ------ | ------ |
| `cnd` | Required | integer | - | Force control condition number to apply. Assigning a wrong type or an unregistered condition number returns 400 Bad Request |

</div>

{% hint style="warning" %}

`cnd` is a number that points to a **force control condition registered in advance** on the controller.
Specifying an unregistered number may cause unintended motion or errors, so please verify that the condition is registered before use.

{% endhint %}

##### response

1) status code
   - 200 : OK
   - 400 : Bad Request
     - When `cnd` is missing or has a wrong type
     - When an unregistered force control condition number is specified
   - 403 : Forbidden
     - When a request is made for an API that is not permitted or not serviced
   - 404 : Not Found

2) response-body

<div style="width: fit-content;">

```json
{ "_type": "JObject"}
```
</div>

##### Related APIs

<div style="width: fit-content;">

| API | Purpose |
| ----- | ------ |
| `fctrl_run` | **Start** force control motion |
| [fctrl_control](./14-fctrl_control.md) | **Change** the force control condition (`cnd`) |
| [fctrl_stop](./15-fctrl_stop.md) | **Halt** force control and motion |
| [joint_traject_init](./7-joint_traject_init.md) | Enter force control trajectory mode with `fctrl_mode : true` |
| [joint_traject_reset_under_fctrl](./12-joint_traject_reset_under_fctrl.md) | Reset the state before re-transmitting a trajectory in `fctrl_mode : true` mode |

</div>

{% hint style="warning" %}

- This is a state changing request, so **do not apply automatic retries.** Even if a timeout occurs, the controller may have already executed the command. Check the controller state before deciding whether to re-run.
- Do not parallelize requests on the client side; reuse a single session to **preserve command order**.
- Do not treat redirect (3xx) responses as normal responses; handle them as errors.

{% endhint %}

##### Usage example

<div style="width: fit-content;">

```fctrl_run
POST /project/force_control/ctrl/run

request-body
{"cnd": 1}

response-body
{'_type': 'JObject'}
```

Python Script example

```python
# test.py
import requests

base_url = "http://192.168.1.150:8888"
# base_url = "http://127.0.0.1:8888"  # hrspace

# Specify connect / read timeouts separately. These are not real-time guaranteed values.
REQUEST_TIMEOUT = (3.05, 10.0)


def post_json(session, path, body):
    """State changing POST. Propagates failures so that subsequent commands do not continue."""
    response = session.post(
        base_url + path,
        json=body,
        timeout=REQUEST_TIMEOUT,
        allow_redirects=False,
    )
    response.raise_for_status()
    if 300 <= response.status_code < 400:
        raise requests.HTTPError(f"Unexpected redirect: {response.status_code}")
    print(f"[INFO] {path} OK: status={response.status_code}")
    response.close()


def fctrl_run(session, cnd):
    """Start force control based motion (Run). Raises on request failure."""
    post_json(session, "/project/force_control/ctrl/run", {"cnd": cnd})


def main():
    with requests.Session() as session:
        print("[ACTION] Starting force control (Run)...")
        fctrl_run(session, 1)


if __name__ == "__main__":
    main()
```
```sh
$ python test.py
[ACTION] Starting force control (Run)...
[INFO] /project/force_control/ctrl/run OK: status=200
```

A 200 response means the request to start force control motion has been accepted.
</div>

[__SOURCE](4-robot/2-post/14-fctrl_control.md)
#### 4.2.14 `fctrl_control`

##### Description

- Supported version : `70.06-00` ↑ (planned)
- `POST` : **Changes the force control condition (`cnd`)** currently being applied.
- Used to replace only the condition without halting the motion after force control motion has been started with [fctrl_run](./13-fctrl_run.md).
- The request only **instructs** the condition change; it takes time until the internal processing of the controller is complete.

##### Prerequisites

The force control function **does not operate on its own.** **All** of the following conditions must be satisfied before using this API.

<div style="width: fit-content;">

| Prerequisite | Details |
| ----- | ------ |
| Force control environment configuration | The force control related **environment configuration must be completed** on the controller. |
| Force control license | The **force control license must be registered** on the controller. |
| Force control trajectory mode | It must be the mode entered by requesting [joint_traject_init](./7-joint_traject_init.md) with `fctrl_mode : true`. |

</div>

{% hint style="danger" %}

If any one of the above conditions is not satisfied, the force control function will not operate.

- It does not operate **if the controller environment configuration is not done or the force control license is missing**.
- **This API cannot be used on its own** unless the mode has `fctrl_mode` of [joint_traject_init](./7-joint_traject_init.md) set to `true`.

{% endhint %}

##### path-parameter

<div style="width: fit-content;">

```python
POST /project/force_control/ctrl/control
```
</div>

##### request-body

<div style="width: fit-content;">

```json
{ "cnd": 2 }
```

| Parameter | Attribute | Type | Default | Description and constraints |
| ----- | ------ | ------ | ------ | ------ |
| `cnd` | Required | integer | - | Force control condition number to change to. Assigning a wrong type or an unregistered condition number returns 400 Bad Request |

</div>

{% hint style="warning" %}

`cnd` is a number that points to a **force control condition registered in advance** on the controller.
Specifying an unregistered number may cause unintended motion or errors, so please verify that the condition is registered before use.

{% endhint %}

##### response

1) status code
   - 200 : OK
   - 400 : Bad Request
     - When `cnd` is missing or has a wrong type
     - When an unregistered force control condition number is specified
   - 403 : Forbidden
     - When a request is made for an API that is not permitted or not serviced
   - 404 : Not Found

2) response-body

<div style="width: fit-content;">

```json
{ "_type": "JObject"}
```
</div>

##### Difference from `fctrl_run`

<div style="width: fit-content;">

| Category | [fctrl_run](./13-fctrl_run.md) | `fctrl_control` |
| ----- | ------ | ------ |
| Role | **Start** force control motion | **Change** the force control condition in effect |
| When to use | Force control not running | After motion has been started with [fctrl_run](./13-fctrl_run.md) |
| path | `/project/force_control/ctrl/run` | `/project/force_control/ctrl/control` |
| request-body | `{"cnd": <condition number>}` | `{"cnd": <condition number>}` |

</div>

{% hint style="warning" %}

- Changing the condition **while force control is running** immediately alters the behavior of the robot. Please verify the force/speed changes caused by the condition change in advance before use.
- This is a state changing request, so **do not apply automatic retries.** Even if a timeout occurs, the controller may have already executed the command. Check the controller state before deciding whether to re-run.
- Do not parallelize requests on the client side; reuse a single session to **preserve command order**.
- Do not treat redirect (3xx) responses as normal responses; handle them as errors.

{% endhint %}

##### Usage example

<div style="width: fit-content;">

```fctrl_control
POST /project/force_control/ctrl/control

request-body
{"cnd": 2}

response-body
{'_type': 'JObject'}
```

Python Script example

```python
# test.py
import requests

base_url = "http://192.168.1.150:8888"
# base_url = "http://127.0.0.1:8888"  # hrspace

# Specify connect / read timeouts separately. These are not real-time guaranteed values.
REQUEST_TIMEOUT = (3.05, 10.0)


def post_json(session, path, body):
    """State changing POST. Propagates failures so that subsequent commands do not continue."""
    response = session.post(
        base_url + path,
        json=body,
        timeout=REQUEST_TIMEOUT,
        allow_redirects=False,
    )
    response.raise_for_status()
    if 300 <= response.status_code < 400:
        raise requests.HTTPError(f"Unexpected redirect: {response.status_code}")
    print(f"[INFO] {path} OK: status={response.status_code}")
    response.close()


def fctrl_run(session, cnd):
    """Start force control based motion (Run). Raises on request failure."""
    post_json(session, "/project/force_control/ctrl/run", {"cnd": cnd})


def fctrl_control(session, cnd):
    """Change the force control condition (Control). Raises on request failure."""
    post_json(session, "/project/force_control/ctrl/control", {"cnd": cnd})


def main():
    # Reuse the same session to preserve command order.
    with requests.Session() as session:
        print("[ACTION] Starting force control (Run)...")
        fctrl_run(session, 1)

        print("[ACTION] Changing force control cnd...")
        fctrl_control(session, 2)


if __name__ == "__main__":
    main()
```
```sh
$ python test.py
[ACTION] Starting force control (Run)...
[INFO] /project/force_control/ctrl/run OK: status=200
[ACTION] Changing force control cnd...
[INFO] /project/force_control/ctrl/control OK: status=200
```

A 200 response means the request to change the force control condition has been accepted.
</div>

[__SOURCE](4-robot/2-post/15-fctrl_stop.md)
#### 4.2.15 `fctrl_stop`

##### Description

- Supported version : `70.06-00` ↑ (planned)
- `POST` : Requests a **halt of force control and motion (Halt)**.
- Halts the force control motion started with [fctrl_run](./13-fctrl_run.md).
- The request only **instructs** the halt; it takes time until the internal termination processing of the controller is complete.
- There are no input parameters.

{% hint style="danger" %}

This API **does not replace a hardware emergency stop.**

Because it is a software halt request that travels over the network, an immediate stop is not guaranteed when communication is delayed or disconnected.
For safety related stops, always use a hardware emergency stop device.

{% endhint %}

##### Prerequisites

The force control function **does not operate on its own.** **All** of the following conditions must be satisfied before using this API.

<div style="width: fit-content;">

| Prerequisite | Details |
| ----- | ------ |
| Force control environment configuration | The force control related **environment configuration must be completed** on the controller. |
| Force control license | The **force control license must be registered** on the controller. |
| Force control trajectory mode | It must be the mode entered by requesting [joint_traject_init](./7-joint_traject_init.md) with `fctrl_mode : true`. |

</div>

{% hint style="danger" %}

If any one of the above conditions is not satisfied, the force control function will not operate.

- It does not operate **if the controller environment configuration is not done or the force control license is missing**.
- **This API cannot be used on its own** unless the mode has `fctrl_mode` of [joint_traject_init](./7-joint_traject_init.md) set to `true`.

{% endhint %}

##### path-parameter

<div style="width: fit-content;">

```python
POST /project/force_control/ctrl/stop
```
</div>

##### request-body

<div style="width: fit-content;">

```
{} : no input parameters
```
</div>

##### response

1) status code
   - 200 : OK
   - 400 : Bad Request
   - 403 : Forbidden
     - When a request is made for an API that is not permitted or not serviced
   - 404 : Not Found

2) response-body

<div style="width: fit-content;">

```json
{ "_type": "JObject"}
```
</div>

##### Related APIs

<div style="width: fit-content;">

| API | Purpose |
| ----- | ------ |
| [fctrl_run](./13-fctrl_run.md) | **Start** force control motion |
| [fctrl_control](./14-fctrl_control.md) | **Change** the force control condition (`cnd`) |
| `fctrl_stop` | **Halt** force control and motion |
| [joint_traject_off](./10-joint_traject_off.md) | **Exit** external trajectory mode |
| [emergency_stop](./5-emergency_stop.md) | Emergency stop |

</div>

{% hint style="warning" %}

- If the force control trajectory mode (`fctrl_mode : true` of [joint_traject_init](./7-joint_traject_init.md)) was used together, exiting the trajectory mode must be performed separately with [joint_traject_off](./10-joint_traject_off.md). Please confirm that the exit is complete by checking that [joint_traject_mode](../1-get/10-joint_traject_mode.md) becomes `false`.
- This is a state changing request, so **do not apply automatic retries.** Even if a timeout occurs, the controller may have already performed the halt. Check the controller state before deciding whether to re-run.
- Even if the client program terminates due to an error or `Ctrl+C`, **robot motions already accepted may continue.** Terminating the program does not mean the robot stops.
- Do not treat redirect (3xx) responses as normal responses; handle them as errors.

{% endhint %}

##### Usage example

<div style="width: fit-content;">

```fctrl_stop
POST /project/force_control/ctrl/stop

request-body
{}

response-body
{'_type': 'JObject'}
```

Python Script example

```python
# test.py
import requests

base_url = "http://192.168.1.150:8888"
# base_url = "http://127.0.0.1:8888"  # hrspace

# Specify connect / read timeouts separately. These are not real-time guaranteed values.
REQUEST_TIMEOUT = (3.05, 10.0)


def post_json(session, path, body):
    """State changing POST. Propagates failures so that subsequent commands do not continue."""
    response = session.post(
        base_url + path,
        json=body,
        timeout=REQUEST_TIMEOUT,
        allow_redirects=False,
    )
    response.raise_for_status()
    if 300 <= response.status_code < 400:
        raise requests.HTTPError(f"Unexpected redirect: {response.status_code}")
    print(f"[INFO] {path} OK: status={response.status_code}")
    response.close()


def fctrl_stop(session):
    """Request a halt of force control and motion (Halt). Does not replace a hardware emergency stop."""
    post_json(session, "/project/force_control/ctrl/stop", {})


def main():
    with requests.Session() as session:
        print("[ACTION] Stopping force control (Halt)...")
        fctrl_stop(session)


if __name__ == "__main__":
    main()
```
```sh
$ python test.py
[ACTION] Stopping force control (Halt)...
[INFO] /project/force_control/ctrl/stop OK: status=200
```

A 200 response means the halt request has been accepted. Whether the halt is complete must be confirmed from the controller state.
</div>

[__SOURCE](4-robot/2-post/16-joystick_joy.md)
#### 4.2.16 `joystick/joy`

##### Description

- Supported version: `70.04-00` ↑
- `POST`: Jogs the robot in the direction specified by an external device.
- This API is for **directional jogging** only. It does not provide speed control proportional to stick deflection or modify the robot path while a job is running.

##### Prerequisites

1. Assign an input signal to **Joystick jog enable** and keep it **ON** while using joystick mode.
   - **TP630:** System → 4: Application Parameter → 16: Joystick mode → General settings → Enter the Joystick jog enable signal number → OK
   - For example, entering signal number `0` in the **Joystick jog enable** field assigns `di0`. The `di0` signal must be **ON** to use the joystick.
2. On the same screen, set **Execution type** to **Open-api**.
3. The motor must be **on**, and the controller must be in **Remote Auto mode**.
4. No **job or task** may be running.

See also: [Joystick mode](https://hrbook-hrc.web.app/#/view/doc-hi6-operation/en-tp630/7-system/5-application-parameter/16-joystick-mode/README?cont_model=Hi6)


##### path-parameter

<div style="max-width: fit-content;">

```text
POST /project/robot/joystick/joy
```

##### request-body

```json
{
  "axes": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
}
```

</div>

Send all 10 values in `axes` and use `0` for unused axes.

Jogging uses the current mechanism, [jog coordinate system](./4-crd_sys.md), [tool](./3-tool_no.md), and jog speed settings.

###### Direction mapping by index

| index | `-1` | `0` | `1` |
|:---:|:---|:---:|:---|
| 0 | Left | Neutral | Right |
| 1 | Forward | Neutral | Backward |
| 2 | Down | Neutral | Up |
| 3 | R2- | Neutral | R2+ |
| 4 | B- | Neutral | B+ |
| 5 | R1- | Neutral | R1+ |
| 6 | R3- | Neutral | R3+ |
| 7 | J8- | Neutral | J8+ |
| 8, 9 | Not used | **Send 0** | Not used |

The table shows jog key directions. The actual direction of movement may vary with the settings and robot model.

##### Precautions

On first use, verify the direction of movement at low speed using approved safety procedures.

{% hint style="warning" %}
**An empty or short array may leave previous jog inputs active. To set all jog inputs to neutral, send ten `0` values.**

A neutral request alone does not confirm that the robot has stopped.
{% endhint %}

###### Receive timeout

- The jog input timeout is **300 ms**. If the jogging conditions remain satisfied and no valid request is received within this period, the jog input is cleared.
- After communication is restored or the jogging conditions are met again, do not automatically resend the previous direction. Verify that the inputs are neutral and that the conditions for restarting are met.

{% hint style="warning" %}
The 300 ms timeout is not the robot's stopping time. This API does not replace an emergency stop or personnel safeguarding devices.
{% endhint %}

##### response

1) status code
   - 200 : OK
     - The request was processed successfully. This does not indicate that the robot has completed a move or come to a stop.
   - 400 : Bad Request
     - The request body could not be parsed, the operating conditions were not met, or `axes` was invalid.
   - 404 : Not Found

2) response-body

<div style="max-width: fit-content;">

   ```json
   {}
   ```

3) error code
   - -39010: A prerequisite was not met.
   - -39011: The `axes` input was invalid.

##### Example

```json
POST /project/robot/joystick/joy

request-body
{
  "axes": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
}
```

Python script example

```python
import requests


def post_joystick_joy() -> requests.Response:
    base_url = "http://192.168.1.150:8888"
    url = f"{base_url}/project/robot/joystick/joy"
    body = {"axes": [0] * 10}

    return requests.post(url, json=body)


response = post_joystick_joy()
print((response.status_code, response.json()))
```

```sh
$python test.py
(200, {})
```

</div>

[__SOURCE](5-io_plc/README.md)
# 5. I/O PLC

- Reads or sets the input/output values of the built-in PLC.
[__SOURCE](5-io_plc/1-get/README.md)
## 5.1 io_plc/get

- Sends a GET request for input/output values of a built-in PLC.
- Receive a response by setting the correct path-parameter and query-parameter for each API.
[__SOURCE](5-io_plc/1-get/1-relay-value.md)
#### 5.1.1 `get relay values`

##### Description

- `GET` :Obtain the relay value for the entire object type.

##### path-parameter

```python
GET /project/plc/[{obj_type}{obj_idx}_]{relay_type}/val_s32
```

##### path-variable

[relay expression](https://hrbook-hrc.web.app/#/view/doc-hi6-embedded-plc/en/3-relay/2-relay-expression?cont_model=${cont_model}) (lowercase letter)

* (`{obj_type}{obj_idx}_` must be specified for `di`, `do`, `x`, and `y`. The remaining `relay_type` is not specified.)

- `obj_type` : object type
  - `fb`
  - `fn`

- `obj_idx` : object index (fb: 0~9, fn: 0~63)

- `relay_type` : `di`, `do`, `x`, `y`, `m`, `s`, `r`, `k`

	

##### query-parameter

- `st` : start byte index (default: 0)
- `len` : number of words (default: 8)


##### Example

```python
request url:
GET /project/plc/s/val_s32

response-body:
[
    16975105,
    132579331,
    252449291,
    406585366,
    327681,
    712706500,
    118947845,
    28
]
```

```python
request url:
GET /project/plc/m/val_s32?st=32&len=4

response-body:
[
    0,
    -2139095040,
    0,
    134217728
]
```

Python Script Example

```python
# test.py
import requests

def get_relay_value() -> dict:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/plc/m/val_s32'
    query_parameter = {"st": "32", "len": "4"}

    response = requests.get(url = base_url + path_parameter, params = query_parameter)

    return response.json()

print(f"{get_relay_value()}")
```
```sh
$python test.py
[0, 0, 0, 0]
```

[__SOURCE](5-io_plc/1-get/2-ios-dio.md)
#### 5.1.2 `ios/dio/{dio_val}`

##### Description

- `GET` : Obtain user IO values.
- Please refer to the [sio api](./3-ios-sio.md) for system input/output values.

##### path-parameter

<div style="max-width: fit-content;">

```python
GET /project/control/ios/dio/{dio_val}
```

</div>

##### path-variable

- `dio_val` :
  - `di_val` : Get the input(di) value.
  - `do_val` : Get the output(do) value.

##### query-parameter

- `type` : Type of io value
  - di or do : bit
  - dib or dob : signed-byte
  - diw or dow : signed-word (2byte)
  - dil or dol : signed-dword (4yte)
  - dif or dof : float
- `blk_no` : block number (0~9)
- `sig_no` : signal index (0~)

##### response

1) status code
   - 200 : OK
   - 400 : Bad Request
   - 403 : Forbidden
   - 404 : Not Found

2) response-body
	- Returns a signed decimal value upon successful response
		<div style="width: fit-content;">

		```json
		{"_type" : "JObject", "val" : -99}
		```

		</div>


##### Example

<div style="max-width: fit-content;">

- Get the fb2.dob3 value. (Result : 0b11001000 = 0xc8 = -56)

```python
request url:
GET /project/control/ios/dio/do_val?type=dob&blk_no=2&sig_no=3

response-body:
{
    "_type" : "JObject",
    "val" : -56,
}
```

Python Script Example

```python
# test.py
import requests

BASE_URL = "http://127.0.0.1:8888"


def get_do_val(sig_no: int = 0) -> requests.Response:
    path = "/project/control/ios/dio/do_val"
    params = {"type": "dob", "blk_no": 0, "sig_no": sig_no}
    return requests.get(BASE_URL + path, params=params)


def get_di_val(sig_no: int = 0) -> requests.Response:
    path = "/project/control/ios/dio/di_val"
    params = {"type": "dib", "blk_no": 0, "sig_no": sig_no}
    return requests.get(BASE_URL + path, params=params)


def extract_u8(res: requests.Response) -> int:
    assert res is not None, "response is necessary."

    res.raise_for_status()

    payload = res.json()
    if "val" not in payload:
        raise KeyError(f"no 'val' in response: {payload}")

    # MSB (Most Significant Bit) -> LSB (Least Significant Bit)
    return int(payload["val"]) & 0xFF


def lsb_first(u8: int) -> str:
    # LSB -> MSB
    return format(u8, "08b")[::-1]


do_u8 = extract_u8(get_do_val(2))
di_u8 = extract_u8(get_di_val(1))

print("do value:", lsb_first(do_u8))
print("di value:", lsb_first(di_u8))

```
```sh
# (when fb0.do18 = 1, fb0.do20 = 1 / fb0.di14 = 1)
$python test.py
do value: 00101000
di value: 00000010
```

</div>

[__SOURCE](5-io_plc/1-get/3-ios-sio.md)
#### 5.1.3 `ios/sio/{sio_val}`

##### Description

- `GET` : Get system IO values.

##### path-parameter

```python
GET /project/control/ios/sio/{sio_val}
```

##### path-variable

- `sio_val` :
  - `si_val` : Get the input(si) value.
  - `so_val` : Get the output(so) value.

##### query-parameter

- `type` : Type of io value
  - si or so : bit
  - sib or sob : signed-byte
  - siw or sow : signed-word (2byte)
  - sil or sol : signed-dword (4yte)
  - sif or sof : float
- `sig_no` : signal index (0~)


##### Example

- Get sib1 value. (Result : 0b00000010 = 0x02 = 2)

```python
request url:
GET /project/control/ios/sio/si_val?type=sib&sig_no=1

response-body:
{
    "_type" : "JObject",
    "val" : 2,
}
```

Python Script Example

```python
# test.py
import requests

def get_sio_val() -> dict:
    base_url        = 'http://192.168.1.150:8888'
    path_parameter  = '/project/control/ios/sio/so_val'
    query_parameter = { 'type': 'sob', 'sig_no': 3 }
    
    response = requests.get(url = base_url + path_parameter, params = query_parameter).json()

    return response

print(get_sio_val())
```
```sh
$python test.py
{'_type': 'JObject', 'val': 0}
```

[__SOURCE](5-io_plc/2-post/README.md)
## 5.2 io_plc/post

- Sends a POST request for input/output values from a built-in PLC.
- You must write the correct request-body for each API.
[__SOURCE](5-io_plc/2-post/1-set_relay_value.md)
#### 5.2.1 `set relay values`

##### Description

- `POST` : Set the relay value.

##### path-parameter

```python
POST /project/plc/set_relay_value
```

##### request-parameter

- `name` : Enter the relay name you want to set according to [relay expression](https://hrbook-hrc.web.app/#/view/doc-hi6-embedded-plc/en/3-relay/2-relay-expression?cont_model=${cont_model}).
- `value` : Please pay attention to 'data-type' in the notation above and enter the value you want to set.
```json
{
    "name": "fb3.dof14",
    "value": "2.718"
}
```

##### Example

```json
request url:
POST /project/plc/set_relay_value

request-body:
{
    "name": "fb1.do0",
    "value": "1"
}
```

Python Script Example

```python
# test.py
import requests

def get_relay_value() -> dict:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/plc/fb1_do/val_s32'
 
    response = requests.get(url = base_url + path_parameter)

    return response.json()

def post_set_relay_value() -> int:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/plc/set_relay_value'
    head           = {'Content-Type': 'application/json; charset=utf-8'}
    body           = {"name": "fb1.do0", "value": 1}
 
    response = requests.post(url = base_url + path_parameter, headers = head, json = body)
 
    return response.status_code

print(f"{get_relay_value()}")
print(f"response: {post_set_relay_value()}")
print(f"{get_relay_value()}")
```
```sh
$python test.py
[0, 0, 0, 0, 0, 0, 0, 0]
response: 200
[1, 0, 0, 0, 0, 0, 0, 0]
```

[__SOURCE](5-io_plc/2-post/2-ios-dio.md)
#### 5.2.2 `ios/dio/{do_val}`

##### Description

- `POST` : Change digital output.

##### path-parameter

```python
POST /project/control/ios/dio/do_val
```

##### request-body

```json
{
    "type": "do",
    "blk_no": 1,
    "sig_no": 1,
    "val": 1
}
```


##### query-parameter

- `type` : Type of io value
  - do : bit
  - dob : signed-byte
  - dow : signed-word (2byte)
  - dol : signed-dword (4yte)
  - dof : float
- `blk_no` : block number (0~9)
- `sig_no` : signal index (0~)
- `val` : Setting value you want to change


##### Example

```python
request url:
POST /project/control/ios/dio/do_val

request-body:
{
    "type": "do",
    "blk_no": 2,
    "sig_no": 3,
    "val": -99
}
```

Python Script Example

- Please refer to [here](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200) for the response HTTP status code.
```python
# test.py
import requests

def post_do_val() -> int:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/control/ios/dio/do_val'
    head           = {'Content-Type': 'application/json; charset=utf-8'}
    body           = {"type": "dob", "blk_no": 2, "sig_no": 3,"val": -99}

    response = requests.post(url = base_url + path_parameter, headers = head,  json = body)
    return response.status_code

print(f"response: {post_do_val()}")
```
```sh
$python test.py
response: 200
```

[__SOURCE](6-log_manager/README.md)
# 6. event-log

- Outputs errors, warnings, execution history, etc. recorded in the controller.

[__SOURCE](6-log_manager/1-get/README.md)
## 6.1 log_manager/get

- Send a GET request for errors, warnings, and execution history recorded in the controller.
- Receive a response by setting the correct path-parameter and query-parameter for each API.
[__SOURCE](6-log_manager/1-get/1-search.md)
#### 6.1.1 search

##### Description

- `GET` : View the event log using the specified filter conditions.

##### path-parameter

```python
GET /logManager/search
```

##### query-parameter

- `n_item` : Number of requested events (default=100)
- `cat_p` : Request category filter (category positive). Specify the letters representing each type by combining them with a comma (,). (cat_p=E,W,N)
  - `E` : Error
  - `W` : Warning
  - `N` : Notice
  - `S` : Start/Stop
  - `O` : user's Operation
  - `I` : I/O, relay value
  - `P` : Periodic state
  - `H` : History
  - `C` : Console out
  - `M` : Miscellany
- `id_min` : min id filter. (optional)
  - Every event has a unique event ID (eid). (0~)  
    If you request a history by adding 1 to the maximum ID of the previously received events and specifying it in `id_min`, you can obtain only the newly occurring history, excluding the events already received.
  - However, when the event ID in the controller reaches the maximum value (0xffffffffffffffff), it is generated again starting from 0.  
    Filtering is applied appropriately by taking these situations into consideration.  
    For example, if id_min is 0xfffffffffffffffa, events with ids such as 0, 1, and 2 are not filtered out but are included in the response.
- `id_max` : max id filter. (optional)
- `ts_min` : min timestamp filter. (optional)
  - Year/Month/Date Hour:Minute:Second.Millisecond Format. e.g. 2023/11/20 18:50:30.955
- `ts_max` : max timestamp filter. (optional)
  - Year/Month/Date Hour:Minute:Second.Millisecond Format. e.g. 2023/11/20 18:50:30.955

##### response-body

- `id` : event ID
- `ts` : timestamp
- `cat` : event category
- `code` : event code number
- `aux` : event auxiliary info. Up to 280 characters.
  - In case of errors, warnings, and start/stop, snapshot information is included.

```json
{ "id" : 19964, "ts" : "2023/11/20 15:53:11.275", "cat" : "E", "code" : "11,0,0", "aux" : "{ 'pc' : '20/3/1', 'j1' : 18.525, 'j2' : 105.000, 'j3' : -2.577, 'j4' : -14.432, 'j5' : -0.776, 'j6' : 0.314, 'sin' : '00 01 00 00 00 00 00 00', 'sout' : '05 08 06 00 00 00 00 01', 'din' : '00 00 80 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 C0', 'dout' : '00 00 80 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 C0' }" }
{ "id" : 18314, "ts" : "2023/11/20 15:05:33.788", "cat" : "H", "code" : "hist", "aux" : "(    976)Power saving = on " }
{ "id" : 18313, "ts" : "2023/11/20 15:05:33.788", "cat" : "H", "code" : "hist", "aux" : "(=Stamp=)[2023/11/20 15:05:33](+299996445us) " }
{ "id" : 18312, "ts" : "2023/11/20 15:05:33.787", "cat" : "N", "code" : "5", "aux" : "{ 'pc' : '20/3/1' }" }
{ "id" : 18267, "ts" : "2023/11/20 15:00:33.791", "cat" : "H", "code" : "hist", "aux" : "(   2001)    .end ;(P20/S3/F1) " }
{ "id" : 18266, "ts" : "2023/11/20 15:00:33.789", "cat" : "H", "code" : "hist", "aux" : "( 738785)S3  .move P,spd=500mm/sec,accu=4,tool=0 " }
```

##### Example

<blockquote>

```python
request url:
GET /logManager/search?cat_p=O&id_max=24258&id_min=24253

response-body:
{
    { "id" : 24258, "ts" : "2023/11/28 16:53:31.239", "cat" : "O", "code" : "K.Click", "aux" : "Right" }
    { "id" : 24257, "ts" : "2023/11/28 16:53:30.462", "cat" : "O", "code" : "K.Down", "aux" : "SHIFT" }
    { "id" : 24256, "ts" : "2023/11/28 16:53:23.450", "cat" : "O", "code" : "K.Up", "aux" : "CTRL" }
    { "id" : 24255, "ts" : "2023/11/28 16:53:23.045", "cat" : "O", "code" : "K.Down", "aux" : "CTRL" }
    { "id" : 24254, "ts" : "2023/11/28 16:53:13.695", "cat" : "O", "code" : "K.Up", "aux" : "CTRL" }
    { "id" : 24253, "ts" : "2023/11/28 16:53:13.202", "cat" : "O", "code" : "K.Down", "aux" : "CTRL" }
}
```

</blockquote>

Python Script Example

```python
# test.py
import requests

def get_log_search() -> str:
    base_url        = 'http://192.168.1.150:8888'
    path_parameter  = '/logManager/search'
    query_parameter = { 
                        'cat_p':  "P,O", 
                        'id_max': "24256", 
                        'id_min': "24251" 
                      }
    
    response = requests.get(url=base_url + path_parameter, params=query_parameter)

    return response.text

print(get_log_search())
```
```sh
$python test.py
{ "id" : 24256, "ts" : "2023/11/28 16:53:23.450", "cat" : "O", "code" : "K.Up", "aux" : "CTRL" }
{ "id" : 24255, "ts" : "2023/11/28 16:53:23.045", "cat" : "O", "code" : "K.Down", "aux" : "CTRL" }
{ "id" : 24254, "ts" : "2023/11/28 16:53:13.695", "cat" : "O", "code" : "K.Up", "aux" : "CTRL" }
{ "id" : 24253, "ts" : "2023/11/28 16:53:13.202", "cat" : "O", "code" : "K.Down", "aux" : "CTRL" }
{ "id" : 24252, "ts" : "2023/11/28 16:53:13.036", "cat" : "P", "code" : "fb7.dil", "aux" : "00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000" }
{ "id" : 24251, "ts" : "2023/11/28 16:53:13.036", "cat" : "P", "code" : "fb7.dol", "aux" : "00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000,00000000" }
```

[__SOURCE](7-file_manager/README.md)
# 7. file_manager

- This covers functions such as reading file information from the controller, changing file names, and transferring files.
- Functions for checking the existence of a directory or creating and deleting it are also covered.
[__SOURCE](7-file_manager/1-get/README.md)
## 7.1 file_manager/get

[__SOURCE](7-file_manager/1-get/1-files.md)
#### 7.1.1 `files`

##### Description

- `GET` : The file contents are responded to from the controller.

##### path-parameter

```python
GET /file_manager/files
```

##### query-parameter

query-parameter must be entered.  

```text
?pathname=project/jobs/0001.job
```

- `pathname` : File name to get

##### status code

- 200 : Request succeeded
  - Return file contents
- 403 : Request failed
  - Return error status code when file does not exist

##### Example

<blockquote>

```
${cont_model}
`-- project
    |-- jobs
    |   `-- 0001.job   <- target
    |-- lads
    |-- log
    |-- vars   
    |-- ...
    `-- ${cont_model:lower}_proj.json
```

```python
request url:
GET /file_manager/files?pathname=project/jobs/0001.job

response-body:
{
    Hyundai Robot Job File; { version: 2.0 ... }
    ...
}
```

</blockquote>

Python Script Example

```python
# test.py
import requests

def print_file_contents() -> None:
    base_url	    = "http://192.168.1.150:8888"
    path_parameter  = "/file_manager/files"
    query_parameter = {"pathname": "project/jobs/0001.job"}

    response = requests.get(url=base_url + path_parameter, params=query_parameter)

    print(f'response: {response.status_code}')
    print(response.text)

print_file_contents()
```
```sh
$python test.py
response: 200
Hyundai Robot Job File; { version: 2.0, mech_type: "576(HH020-03)", total_axis: 6, aux_axis: 0 }
     Pose P1 =po1 = Pose(10, 90, 0, 0, -30, 0, -1240.8)
     Pose P2
     Pose P3
     Pose P4
S1   move P,tg=po1,spd=100%,accu=0,tool=1
S2   move P,tg=po1,spd=100%,accu=0,tool=1
S3   move P,tg=po1,spd=100%,accu=0,tool=1
S4   move P,tg=po1,spd=100%,accu=0,tool=1
     end
```

[__SOURCE](7-file_manager/1-get/2-file_info.md)
#### 7.1.2 `file_info`

##### Description

- `GET` : Obtain information about that file based on the file path.

##### path-parameter

```python
GET /file_manager/file_info
```

##### query-parameter

query-parameter must be entered.  

```text
?pathname=project/jobs/0001.job
```

- `pathname` : target file path

##### response-body

- [file information](../../99-schema/file_info)
- If the file does not exist, `404 Not Found`

##### Example

<blockquote>

```
${cont_model}
`-- project
    |-- jobs
    |   `-- 0001.job <- target 
    |-- lads
    |-- log
    |-- vars
    |-- ...
    `-- ${cont_model:lower}_proj.json
```

```python
request url:
GET /file_manager/file_info?pathname=project/jobs/0001.job

response-body:
{
    "mday": 10,
    "sec": 52,
    "fname": "0001.job",
    "wday": 5,
    "size": 40,
    "year": 2023,
    "hour": 8,
    "readonly": false,
    "month": 11,
    "is_dir": false,
    "min": 35
}
```

</blockquote>

Python Script Example

```python
# test.py
import requests

def get_file_info() -> dict:
    base_url         = "http://192.168.1.150:8888"
    path_parameter   = "/file_manager/file_info"
    query_parameter  = {"pathname": "project/${cont_model:lower}_proj.json"}

    response = requests.get(url = base_url + path_parameter, params = query_parameter)

    return response.json()

print(get_file_info())
```
```sh
$python test.py
{'mday': 31, 'sec': 40, 'fname': '${cont_model:lower}_proj.json', 'wday': 2, 'size': 130551, 'year': 2023, 'hour': 7, 'readonly': False, 'month': 10, 'is_dir': False, 'min': 57}
```

[__SOURCE](7-file_manager/1-get/3-file_list.md)
#### 7.1.3 `file_list`

##### Description

- `GET` : Obtain a list of files and directories.

##### path-parameter

```python
GET /file_manager/file_list
```

##### query-parameter

query-parameter must be entered.  

```text
?path=project/jobs&incl_file=true&incl_dir=false
```

|key|description|
|:---|:---|
|`path`|Target path you want to check|
|`incl_file`|Whether to include files when outputting the list|
|`incl_dir`|Whether to include directories when outputting the list|


##### status code

- 200 : Request succeeded
  - return [file information](../../99-schema/file_info) `list`
- 403 : Request failed
  - no file exists


##### Example

<blockquote>

```
${cont_model}
`-- project     <- target
    |-- jobs
    |   `-- 0001.job
    `-- ${cont_model:lower}_proj.json
```

```python
request url:
GET /file_manager/file_list?path=project&incl_file=true&incl_dir=true

response-body:
[
    {
        "mday": 20,
        "sec": 24,
        "fname": "jobs",
        "wday": 1,
        "size": 8192,
        "year": 2023,
        "hour": 18,
        "readonly": false,
        "month": 11,
        "is_dir": true,
        "min": 12
    },
    {
        "mday": 31,
        "sec": 40,
        "fname": "${cont_model:lower}_proj.json",
        "wday": 2,
        "size": 130551,
        "year": 2023,
        "hour": 7,
        "readonly": false,
        "month": 10,
        "is_dir": false,
        "min": 57
    },
           ...
]
```

</blockquote>

Python Script Example

```python
# test.py
import requests

def print_file_list() -> None:
    base_url = "http://192.168.1.150:8888"
    path_parameter = "/file_manager/file_list"
    query_parameter = {"incl_file": "true", "incl_dir": "true", "path": "project"}

    response = requests.get(url=base_url + path_parameter, params=query_parameter)

    for x in response.json()[:3]:
        print(x)

print_file_list()
```
```sh
$python final_test.py 
{'mday': 20, 'sec': 8, 'fname': 'jobs', 'wday': 1, 'size': 8192, 'year': 2023, 'hour': 21, 'readonly': False, 'month': 11, 'is_dir': True, 'min': 50}
{'mday': 1, 'sec': 50, 'fname': 'vars', 'wday': 3, 'size': 8192, 'year': 2023, 'hour': 12, 'readonly': False, 'month': 11, 'is_dir': True, 'min': 29}
{'mday': 17, 'sec': 10, 'fname': 'lads', 'wday': 4, 'size': 8192, 'year': 2023, 'hour': 13, 'readonly': False, 'month': 8, 'is_dir': True, 'min': 47}
```

[__SOURCE](7-file_manager/1-get/4-file_exist.md)
#### 7.1.4 `file_exist`

##### Description

- `GET` : Obtain the existence of the target file.

##### path-parameter

```python
GET /file_manager/file_exist
```

##### query-parameter

query-parameter must be entered.  

```text
?pathname=project/jobs/0001.job
```

- `pathname` : target file path

##### response-body

- `true` (file exists)
- `false` (no file exist)

##### status code

- 200 : Request succeeded
  - return [file information](../../99-schema/file_info) `list`
- 404 : Request failed
  - not allowed path-parameter


##### Example

<blockquote>

```python
request url:
GET /file_manager/file_exist?pathname=project/jobs/1234.job

response-body: 
false
```
```
${cont_model}
`-- project
    |-- jobs
    |   `-- 0001.job
    `-- ${cont_model:lower}_proj.json
```

</blockquote>

Python Script Example

```python
# test.py
import requests

def is_file_exist() -> str:
    base_url        = 'http://192.168.1.150:8888'
    path_parameter  = '/file_manager/file_exist'
    query_parameter = {'pathname': 'project/jobs/0001.job'}

    response = requests.get(url = base_url + path_parameter, params = query_parameter)

    return response.text

print(is_file_exist())
```
```sh
$python test.py
true
```

[__SOURCE](7-file_manager/2-post/README.md)
## 7.2 file_manager/post

- Sends a POST request for file information from the controller.
- You must write the correct request-body for each API.
[__SOURCE](7-file_manager/2-post/1-rename_file.md)
#### 7.2.1 `rename_file`

##### Description

- `POST` : Change the file name of the target file.

##### path-parameter

```python
POST /file_manager/rename_file
```

##### request-body

```json
{
	"pathname_from" : "project/jobs/0001.job",
	"pathname_to"   : "project/jobs/4321.job"
}
```
- `pathname_from` : File path before change
- `pathname_to` : File path after change

##### status code

- 200 : Request succeeded
  - Works fine
- 400 : Request failed
  - No file exists to rename


##### Example

<blockquote>

```python
request url:
POST /file_manager/rename_file

request-body: 
{
    "pathname_from" : "project/jobs/0001.job",
    "pathname_to"   : "project/jobs/4321.job"
}
```
```
${cont_model}
`-- project
    `-- jobs
        `-- 0001.job   ->   4321.job
```

</blockquote>

Python Script Example

```python
# test.py
import requests

def rename_file():
    base_url        = 'http://192.168.1.150:8888'
    path_parameter  = '/file_manager/rename_file'
    head            = {'Content-Type': 'application/json; charset=utf-8'}
    body            = { "pathname_from" : "project/jobs/0001.job", 
                        "pathname_to"   : "project/jobs/4321.job" }

    response = requests.post(url = base_url + path_parameter, headers = head, json = body)

    return response.status_code

print(f"response: {rename_file()}")
```
```sh
$python test.py
response: 200
```

[__SOURCE](7-file_manager/2-post/2-mkdir.md)
#### 7.2.2 `mkdir`

##### Description

- `POST` : Create a directory in the target path.

##### path-parameter

```python
GET /file_manager/mkdir
```

##### request-body

|key|value|description|
|:---|:---|:---|
|`path`|`str`|Where to create the directory|

##### response-body

- { `path`: ${target path} }

##### status code

- 200 : Request succeeded
  - Directory creation completed in target location
- 400 : Request failed
  - When directory names are duplicated in the target location

##### Example

<blockquote>

```python
request url:
GET /file_manager/mkdir

request-body: 
{
	"path" : "project/jobs/special"
}
```

```
${cont_model}
`-- project
    |-- jobs
    |   `-- special    <- target
    `-- ${cont_model:lower}_proj.json
```


</blockquote>

Python Script Example

```python
# test.py
import requests

def post_mkdir() -> int:
    base_url        = 'http://192.168.1.150:8888'
    path_parameter  = '/file_manager/mkdir'
    head            = {'Content-Type': 'application/json; charset=utf-8'}
    body            = {'path': "project/jobs/special7"}

    response = requests.post(url=base_url + path_parameter, headers=head, json=body)

    return response.status_code

print(f"response: {post_mkdir()}")
```
```sh
$python test.py
response: 200
```

[__SOURCE](7-file_manager/2-post/3-files.md)
#### 7.2.3 `files`

##### Description

- `POST` : Transfer the file to the target path.

##### path-parameter

```python
POST /file_manager/files/{target_filepath}
```

##### path-variable

- `target_filepath` : Target file path including extension.

##### request-body

- `Content-Type` must be `application/octet-stream`.

##### status code

- 200 : Request succeeded
  - Transfer completed

##### Example

<blockquote>

```
${cont_model}
`-- project
    |-- jobs
    |   `-- test.job    <- target
    `-- ${cont_model:lower}_proj.json
```

```python
request url:
POST /file_manager/files/project/jobs/test.job
```

</blockquote>

Python Script Example

```python
# test.py
import requests

def post_file_transfer() -> int:
    base_url        = 'http://192.168.1.150:8888'
    path_parameter  = '/file_manager/files'
    path_value      = '/project/jobs/test.job' #### target

    target_file     = base_url + path_parameter + path_value
    source_file     = 'D:\\temp\\test.job' #### source (path for WindowOS)

    with open(source_file, 'rb') as file:
        response = requests.post(url=target_file, 
                                 data=file, 
                                 headers={'Content-Type': 'application/octet-stream'})

    return response.status_code

print(f"response: {post_file_transfer()}")
```
```sh
$python test.py
response: 200
```

[__SOURCE](7-file_manager/3-delete/README.md)
## 7.3 file_manager/delete

- Send a DELETE request for file information from the controller.
[__SOURCE](7-file_manager/3-delete/1-files.md)
#### 7.3.1 `files`

##### Description

- `DELETE` : Deletes the target file or directory.

##### path-parameter

```python
DELETE /file_manager/files/{target-filepath}
```

##### status code

- 200 : Request succeeded
  - Target deletion completed

##### Example

<blockquote>

```python
request url:
DELETE /file_manager/files/project/jobs/special
```
```
${cont_model}
`-- project
    `-- jobs
        `-- test.job   <- target
```

</blockquote>

Python Script Example

```python
# test.py
import requests

def delete_file() -> int:
    base_url        = 'http://192.168.1.150:8888'
    path_parameter  = '/file_manager/files'
    target_file     = '/project/jobs/test.job'

    response = requests.delete(url = base_url + path_parameter + target_file)

    return response.status_code

print(f"response: {delete_file()}")
```
```sh
$python test.py
response: 200
```

[__SOURCE](8-task/README.md)
# 8.task

- It covers content related to the task.
- You can reset a specific task or all tasks.
- You can read values from local or global variables of the current task or declare new variables.
- During task execution, specific actions (e.g. release) can be taken for a specific work flow (e.g. wait).
[__SOURCE](8-task/1-get/README.md)
## 8.1 task/get

- Send a GET request for information related to the task.
- Receive a response by setting the correct path-parameter and query-parameter for each API.
[__SOURCE](8-task/2-post/README.md)
## 8.2 task/post

- Sends a POST request for information related to the task.
- You must write the correct request-body for each API.
[__SOURCE](8-task/2-post/1-cur_prog_cnt.md)
#### 8.2.1 `task/cur_prog_cnt`

##### Description

- `POST` : Sets the current program counter for the task.

##### path-parameter

```python
POST /project/context/tasks/0/cur_prog_cnt
```

- `0` is the task index. This path sets the program counter for task 0.

##### request-body

- [cur_prog_cnt request parameter](../../99-schema/cur_prog_cnt.md)
- In remote mode, use external selection (`ext_sel: 1`).
- In manual mode, internal selection (`ext_sel: 0`) is available. Internal selection is prohibited in remote mode.
- Send the request while the program is stopped. This API only sets the program counter; it does not start program execution or robot motion.

##### response

1) Status code
   - 200: OK
   - 400: Bad Request
     - The request body failed validation.
     - Requesting external selection (`ext_sel: 1`) in manual mode may also return 400 with `err_code: -1114208`.
   - 403: Forbidden
     - The request is not permitted. A negative `err_code` is returned.
   - 404: Not Found

2) Response body
   - [cur_prog_cnt response parameter](../../99-schema/cur_prog_cnt.md)

3) Error code
   - -1114208: External selection (`ext_sel: 1`) was requested outside remote mode.
   - -1442080: Cannot apply while the program is playing back.
   - -1245280: Invalid program counter.

   After starting/stopping a program via the API, an invalid program counter error may occur. Move the cursor to the top (`idx: 1`) with `set_cur_pc_idx` before retrying.

##### Example

This example uses internal selection in manual mode. To use external selection in remote mode, set `ext_sel` to `1`.

```python
request url:
POST /project/context/tasks/0/cur_prog_cnt

request-body:
{
    "pno":-1,
    "sno":-1,
    "fno":-1,
    "ext_sel":0
}
```

Python Script Example

```python
import requests

def post_cur_prog_cnt() -> dict:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/context/tasks/0/cur_prog_cnt'
    headers        = { 'Content-Type': 'application/json; charset=utf-8' }
    body           = {"pno":-1, "sno":-1, "fno":-1, "ext_sel":0 }

    response = requests.request("POST", base_url + path_parameter, headers=headers, json=body)

    return response.json()

print(post_cur_prog_cnt())
```
```sh
$ python test.py
{'_type': 'JObject', 'sno_new': 0, 'fno_new': 2, 'ln_new': 2, 'ofs_moved': 0}
```

To select step 2 of program 5 in manual mode, send the following body to the same path. `fno: -1` keeps the current function number.

```json
{
    "pno": 5,
    "sno": 2,
    "fno": -1,
    "ext_sel": 0
}
```

[__SOURCE](8-task/2-post/2-reset.md)
#### 8.2.2 `task/reset`

##### Description

<div style="width: fit-content;">

{% hint style="warning" %}

Calling R-code 0 initializes the program counter, which may cause robot malfunctions.<br>
Please use R-code 1 for error reset purposes.<br>
We are not responsible for any issues caused by the indiscriminate calling of R-code 0, ignoring this warning.

{% endhint %}

##### Description

- `POST`: Initializes the step counter and moves to STEP0.
- Utilizes [R-code 1](https://hrbook-hrc.web.app/#/view/doc-hi6-operation/en-tp630/8-r-code/1-use-r-code?cont_model=${cont_model}) or [R-code 0](https://hrbook-hrc.web.app/#/view/doc-hi6-operation/en-tp630/8-r-code/1-use-r-code?cont_model=${cont_model}).  <span style="text-decoration: underline; text-decoration-style: wavy; text-decoration-color: #E82E8C;">
    Codes other than R-code 1 and 0 are not intended operations.
</span>
- If program counter manipulation is required after executing R-code 1, explicitly use the [cur_prog_cnt](./1-cur_prog_cnt.md) and [set_cur_pc_idx](./6-set_cur_pc_idx.md) APIs.

##### path-parameter

```python
# reset all the tasks
POST /project/service/r_code/execute
```

##### request-body

```json
{"code": 0}
```

##### response

1) status code
	- 200 : OK
	- 400 : Bad Request
		- When the request body fails validation
	- 403 : Forbidden
        - When an unauthorized request is made
        - Returns `err_code` (<0). Refer to the error codes below
	- 404 : Not Found

2) response-body
   - code: The requested rcode number is returned
        <div style="width: fit-content;">

		```json
		{"code": 1, ... })
		```

		</div>


##### Example

```python
request url:
POST /project/service/r_code/execute

request-body:
{
    "code":0
}
```

Python Script

```python
import requests


def post_rcode_0() -> int:
    base_url = "http://192.168.1.150:8888"
    path_parameter = "/project/service/r_code/execute"
    head = {"Content-Type": "application/json; charset=utf-8"}
    body = {"code": 0}

    response = requests.post(url=base_url + path_parameter, headers=head, json=body)
    return response.status_code


print(f"response: {post_rcode_0()}")
```
```sh
$python test.py
response: 200
```

[__SOURCE](8-task/2-post/3-assign_var_expr.md)
#### 8.2.3 `assign_var_expr`

##### Description

- `POST` : Reassigns a variable in the current task statement.

##### path-parameter

```python
POST /project/context/tasks[0]/assign_var_expr
```

##### request-body

- `name` : variable name
- `expr` : expression to substitute into variable
- `save` : Whether to save (true/false). This is to save the data in the variable file.
- `scope` : Setting the effective scope of the variable
	|`local`|`global`|`Not set`|
	|:---|:---|:---|
	|local variable|global variable|Full scope (local and global are set automatically)|


```json
{
    "name" : "a",
    "scope": "local",
    "expr" : "14 + 2",
    "save" : "true"
}
```

##### Example

<blockquote>

```text
Hyundai Robot Job File;
    var a = 1234
    end
```

When the above job file is executed and a local variable `a` is declared in the task

```python
request url:
POST /project/context/tasks[0]/assign_var_expr

request-body
{
    "name" : "a",
    "scope": "local",
    "expr" : "465 + 312",
    "save" : "true"
}
```

</blockquote>

Python Script Example

```python
# test.py
import requests

def post_read_var(var_name: str, scope = None) -> int:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/context/tasks[0]/solve_expr'
    head           = {'Content-Type': 'application/json; charset=utf-8'}
    body           = {"expr": f"{var_name}", "scope": f"{scope}"}

    response = requests.post(url = base_url + path_parameter, headers = head, json = body)
 
    return response.json()

def assign_var_expr(var_name: str, scope = None, expression: str = '') -> int:
    base_url         = "http://192.168.1.150:8888"
    path_parameter   = "/project/context/tasks[0]/assign_var_expr"
    head             = {'Content-Type': 'application/json; charset=utf-8'}
    body             = {"name": f"{var_name}", "expr": f"{expression}", "scope": f"{scope}"}

    response = requests.post(url = base_url + path_parameter, headers=head, json=body)

    return response.status_code

print(f"before: {post_read_var('a', 'local')}")
print(f"response: {assign_var_expr('a', 'local', '465 + 312')}")
print(f"after: {post_read_var('a', 'local')}")
```
```sh
$python test.py 
before: 1234
response: 200
after: 777   
```

[__SOURCE](8-task/2-post/4-assign_var_json.md)
#### 8.2.4 `assign_var_json`

##### Description

- `POST` : Reassigns a variable in the current task statement.  

##### path-parameter

```python
POST /project/context/tasks[0]/assign_var_json
```

##### request-body

- `name` : variable name
- `json` : A json format `string` to be substituted into a variable.
- `save` : Save contents (true/false). That is until you save that data to your activity file.
- `scope` : Setting the effective scope of the variable
	|`local`|`global`|`Not set`|
	|:---|:---|:---|
	|local variable|global variable|Full scope (local and global are set automatically)|


```json
{
    "name" : "a",
    "scope": "local",
    "json" : "{\"test\": 10}",
    "save" : "true"
}
```

##### example

<blockquote>

```text
Hyundai Robot Job File;
    var a = 1234
    end
```

When the above job file is executed and a local variable `a` is declared in the task

```python
request url:
POST /project/context/tasks[0]/assign_var_json

request-body
{
    "name" : "a",
    "scope": "local",
    "json" : "{\"test\": 10}",
    "save" : "true"
}
```

</blockquote>

Python Script Example

```python
# test.py
import requests

def post_read_var(var_name: str, scope = None) -> int:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/context/tasks[0]/solve_expr'
    head           = {'Content-Type': 'application/json; charset=utf-8'}
    body           = {"expr": f"{var_name}", "scope": f"{scope}"}

    response = requests.post(url = base_url + path_parameter, headers = head, json = body)
 
    return response.json()

def assign_var_json(var_name: str, scope = None, var_json: str = '') -> int:
    base_url         = "http://192.168.1.150:8888"
    path_parameter   = "/project/context/tasks[0]/assign_var_json"
    head             = {'Content-Type': 'application/json; charset=utf-8'}
    body             = {
                         "name" : f"{var_name}",
                         "scope": f"{scope}",
                         "json" : f"{var_json}",
                         "save" : "true"
                       }

    response = requests.post(url = base_url + path_parameter, headers=head, json=body)

    return response.status_code

print(f"before: {post_read_var('a', 'local')}")
print(f"""response: {assign_var_json('a', 'local', '{"test": 10}')}""")
print(f"after: {post_read_var('a', 'local')}")
```
```sh
$python test.py 
before: 1234
response: 200
after: {'_type': 'JObject', 'test': 10}
```

[__SOURCE](8-task/2-post/5-release_wait.md)
#### 8.2.5 `release_wait`

##### Description

- `POST` : release syntax
- Requirements: After entering `[2: system] - 1: User environment`, click `[Enable]` for `wait(di/wi) release`

##### path-parameter

```python
POST /project/context/tasks[0]/release_wait
```

##### request-body

```json
{}
```

##### status code

- 200 : Request succeeded
- If the wait-release setting is disabled: HTTP 400 from `V70.00-02` onward; HTTP 403 on earlier versions.

##### error code
- -1442069 : User environment configuration error. Please ensure that all prerequisite requirements are satisfied

##### Example

<blockquote>

```json
request url:
POST /project/context/tasks[0]/release_wait

request-body
{}
```

</blockquote>

Python Script Example

```python
import requests

def post_release_wait() -> int:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/context/tasks[0]/release_wait'
    head           = {'Content-Type': 'application/json; charset=utf-8'}
    body           = {}

    response = requests.post(url = base_url + path_parameter, headers = head, json = body)

    return response.status_code

print(f"response: {post_release_wait()}")
```
```sh
$python test.py
response: 200
```

[__SOURCE](8-task/2-post/6-set_cur_pc_idx.md)
#### 8.2.6 `set_cur_pc_idx`

##### Description

- `POST` : Function that positions the current cursor at the index line

##### path-parameter

```python
POST /project/context/tasks[0]/set_cur_pc_idx
```

##### request-body
```json
{
    "idx": 1
}
```

##### Example

<blockquote>

```python
request url:
POST /project/context/tasks[0]/set_cur_pc_idx

request-body
{
    "idx": 2
}
```

</blockquote>

Python Script Example

```python
# test.py
import requests

def set_cur_pc_idx() -> int:
    base_url         = "http://192.168.1.150:8888"
    path_parameter   = "/project/context/tasks[0]/set_cur_pc_idx"
    head             = {'Content-Type': 'application/json; charset=utf-8'}
    body             = {"idx": 1}

    response = requests.post(url = base_url + path_parameter, headers=head, json=body)

    return response.status_code

print(f"response: {set_cur_pc_idx()}")
```
```sh
$python test.py 
response 200 # Cursor position on TP changed
```

[__SOURCE](8-task/2-post/7-solve_expr.md)
#### 8.2.7 `solve_expr`

##### Description

- `POST` : Solve the expression and set the resulting value to a local or global variable of the task.

##### path-parameter

```python
POST /project/context/tasks[0]/solve_expr
```

##### request-body
- `expr` : Enter the expression you want to solve
- `scope` : Sets the scope for `expr`.

	|`local`|`global`|`not set`|
	|:---|:---|:---|
	|local variable|global variable|Full scope (local and global are set automatically)|

```json
{
    "expr" : "a",
    "scope" : "local"
}
```

##### response-body

```json
13 // Reads the expr value within the currently specified scope.
```

##### Example

<blockquote>

```python
# 1. Read the value of "local" variable a declared in the current Task
request url:
GET /project/context/tasks[0]/solve_expr

request-body:
{
    "expr"  : "a",
    "scope" : "local"
}

response-body:
13
```

</blockquote>

<blockquote>

```python
# 2. Read the value of "global" variable a declared in the current Task
request url:
GET /project/context/tasks[0]/solve_expr

request-body:
{
    "expr"  : "a",
    "scope" : "global"
}

response-body:
10
```

</blockquote>

<blockquote>

```python
# 3. Add -234 to the value of local variable a
request url:
GET /project/context/tasks[0]/solve_expr

request-body:
{
    "expr": "a + (-234)"
}

response-body:
1000
```

</blockquote>

Python Script Example
- Execute the following code with the local and global variable a values set in the task area of the robot controller.

```python
# test.py
import requests

def post_read_var(var_name: str, scope = None) -> int:
    base_url       = 'http://192.168.1.150:8888'
    path_parameter = '/project/context/tasks[0]/solve_expr'
    head           = {'Content-Type': 'application/json; charset=utf-8'}
    body           = {"expr": f"{var_name}", "scope": f"{scope}"}

    response = requests.post(url = base_url + path_parameter, headers = head, json = body)
 
    return response.json()

print(f"{post_read_var('a', 'local')}")
print(f"{post_read_var('a', 'global')}")
print(f"{post_read_var('a + (-234)')}")
```
```sh
$python test.py 
1234
10
1000
```

[__SOURCE](8-task/2-post/8-execute_move.md)
#### 8.2.8 `execute_move`

##### Description

- Supported version : `60.28-00` &uparrow;
- `POST` : Moves to the specified pose.

{% hint style="warning" %}
HRSpace users only<br>
execute_move may fail due to a Remote Mode validation error on VRC_${cont_model} v60.30-10 to v60.32-06<br>
→ Use v60.30-09 or earlier, or v60.32-07 or later (Physical ${cont_model:upper} controllers are not affected)
{% endhint %}

##### path-parameter

```python
POST /project/context/tasks[{task index}]/execute_move
```

##### request-body
- `stmt` : Key value in the request body, referring to the statement.
- For details on how to write move statements, please refer to [HRBook](https://hrbook-hrc.web.app/#/view/doc-hrscript/en/5-moving-robot/4-move?cont_model=${cont_model}).

```json
{
    "stmt" : "move SP,spd=1sec,accu=0,tool=1 [0 90 0 0 0 0]"
}
```

##### response

1. status code
- 200 : OK
- 400 : Bad Request
    - The request body failed validation.
- 403 : Forbidden
    - An API request was attempted while not in Remote Mode (effective from v60.30-07).
- 404 : Not Found

2. response-body

- Normal response for v60.30 or earlier

```json
{ "err_code" : 0 }
```

- Normal response for v60.32 or later

```json
{ "_type" : "JObject" }
```

3. error code

- -38500 : API request attempted while not in Remote Mode
- -1442071 : API request attempted while the motor is OFF
- -1442080 : API request attempted during automatic program execution
- -1376272 : Robot language syntax error occurred while processing the API request

Python Script Example
- Input pose command when the motor is on and matches the current robot axes.

```python
# test.py
import requests
import time


def post_execute_move(in_pose: str) -> requests.Response:
    base_url = "http://192.168.1.150:8888"
    # base_url = "http://127.0.0.1:8888"  # hrspace
    path_parameter = "/project/context/tasks[0]/execute_move"
    head = {"Content-Type": "application/json; charset=utf-8"}
    body = {"stmt": f"move SP,spd=1sec,accu=0,tool=1  {str(in_pose)}"}

    response = requests.post(url=base_url + path_parameter, headers=head, json=body)

    return response


poses = ["[-10, 90, -10, 0, 0, 0]", "[-5, 90, 5, 0, 0, 0]", "[0, 90, 0, 0, 0, 0]"]

for idx, pose in enumerate(poses):
    res = post_execute_move(pose)
    print((res.status_code, res.json()))

    if idx < len(poses) - 1:
        time.sleep(1.5)
```
```sh
$python test.py
(200, {'_type': 'JObject'})
(200, {'_type': 'JObject'})
(200, {'_type': 'JObject'})
```

[__SOURCE](9-console/README.md)
# 9. console

- You can use CLI commands of the ${cont_model} controller software.  
- Various actions can be performed using robot language.  
[__SOURCE](9-console/1-get/README.md)
## 9.1 console/get

- Sends a GET request for information related to executing robot commands.  
- The exact path-parameter and query-parameter must be set for each API to receive a response.  
[__SOURCE](9-console/2-post/README.md)
## 9.2 console/post

- Sends a POST request for information related to executing robot commands.  
- The exact request-body must be written for each API.  
[__SOURCE](9-console/2-post/1-execute_cmd.md)
<div style="width: fit-content;">

#### 9.2.1 `execute_cmd`


##### Description

- Supported version : `60.28-00` &uparrow;
- `POST` : Executes console commands for the ${cont_model} controller.  
- You can perform [CLI robot language commands](../.././99-schema/robotlang.md).  

##### path-parameter

```python
POST /console/execute_cmd
```

##### request-body

```json
{
    "cmd_line" : "rl.reinit"
}
```

##### status code

- 200: Request successful  
	- Needs to apply [CLI robot language commands](../.././99-schema/robotlang.md) rules  
	- If a command violates the robot language rules, ecode 1 will be returned as shown below.
		<div style = "width: fit-content;">  
		
		```python
		{'_type': 'JObject', 'ecode': 1}
		```
		</div>
- 400: Request failed
	- Request body failed validation
- 403/4: Request failed
	- Requested an API that is not serviced

##### Example

</blockquote>

Python Script Example
- Commands can be executed in the `motor on` and `remote mode` state.  
- It can be executed when the move command matches the current robot axes.  

```python
# test.py
import time
import requests


class ExecuteCmds:
    request_to = {
        "com": [
            "rl.stop",  # External stop
            "rl.reinit",  # Restart
            "rl.i move P,spd=500mm/sec,accu=4,tool=0  [10, 90, 0, 0, 0, 0]",
            "rl.i move P,spd=500mm/sec,accu=4,tool=0  [-10, 90, 0, 0, 0, 0]",
            "rl.i move P,spd=500mm/sec,accu=4,tool=0  [10, 90, -10, 0, 0, 0]",
            "rl.i move P,spd=500mm/sec,accu=4,tool=0  [-10, 90, 10, 0, 0, 0]",
            "rl.i move P,spd=500mm/sec,accu=4,tool=0  [10, 90, 10, 0, 0, 0]",
            "rl.i move P,spd=500mm/sec,accu=4,tool=0  [10, 90, 0, 0, 0, 0]",
            "rl.i end",
            "rl.start",  # Play
        ],
    }


def post_execute_cmd() -> int:
    base_url = "http://192.168.1.150:8888"
    path_parameter = "/console/execute_cmd"
    head = {"Content-Type": "application/json; charset=utf-8"}

    execute_cmds = ExecuteCmds.request_to["com"]

    response: int = None
    for cmd in execute_cmds:
        data = {"cmd_line": cmd}
        response = requests.post(url=base_url + path_parameter, headers=head, json=data)
        print(f"response: {response}")
        time.sleep(0.1)

    return 200


print(f"response: {post_execute_cmd()}")
```
```sh
$python test.py 
response: <Response [200]>
response: <Response [200]>
response: <Response [200]>
response: <Response [200]>
response: <Response [200]>
response: <Response [200]>
response: <Response [200]>
response: <Response [200]>
response: <Response [200]>
response: <Response [200]>
response: 200
```
</div>
[__SOURCE](10-etc/README.md)
# 10. etc

[__SOURCE](10-etc/1-clock/README.md)
## 10.1 clock

- You can read and set the controller's system time.
[__SOURCE](10-etc/1-clock/1-get/README.md)
#### 10.1.1 clock/get

- Send a GET request for the controller system time.
- Receive a response by setting the correct path-parameter and query-parameter for each API.

[__SOURCE](10-etc/1-clock/1-get/1-date_time.md)
#### 10.1.1.1 `date_time`

##### Description

- `GET` : Obtain the set system time.

##### response-body

- [date time](../../../99-schema/date_time.md)

##### Example

<blockquote>

```python
request url:
GET /clock/date_time

response-body:
{
    "_type": "JObject",
    "year": 2023,
    "mon": 11,
    "day": 20,
    "min": 40,
    "hour": 19,
    "sec": 54
}
```
</blockquote>

Python Script Example

```python
# test.py
import requests

def get_system_time() -> str:
    base_url        = 'http://192.168.1.150:8888'
    path_parameter  = '/clock/date_time'

    response = requests.get(url = base_url + path_parameter).json()

    t = f'[{response["mon"]}/{response["day"]}] {response["hour"]}:{response["min"]}'

    return t

print(get_system_time())
```
```sh
$python test.py
[11/20] 19:55
```

[__SOURCE](10-etc/1-clock/2-put/README.md)
#### 10.1.2 clock/put

- Sends a PUT request to the controller system time.
- You must write the correct request-body for each API.

[__SOURCE](10-etc/1-clock/2-put/1-date_time.md)
#### 10.1.2.1 `date_time`

##### Description

- `PUT` : Change the system time.

##### request-body

- [date time](../../../99-schema/date_time.md)

##### Example

<blockquote>

```python
request url:
PUT /clock/date_time

request-body:
{
    "year": 2023,
    "mon": 10,
    "day": 30,
    "hour": 18,
    "min": 30,
    "sec": 0
}
```
</blockquote>

Python Script Example

```python
# test.py
import requests

def put_system_time() -> int:
    base_url        = 'http://192.168.1.150:8888'
    path_parameter  = '/clock/date_time'
    head            = {'Content-Type': 'application/json; charset=utf-8'}
    body 			= {"year": 2023, "mon": 11, "day": 20, "hour": 21, "min": 2, "sec": 0}

    response = requests.put(url = base_url + path_parameter, headers = head, json = body)

    return response.status_code

print(f"response: {put_system_time()}")
```
```sh
$python test.py
response: 200
```

[__SOURCE](99-schema/README.md)
# 11. Schema

This chapter contains references to various enumerations and structures used in Open API.


[__SOURCE](99-schema/crdsys.md)
### `crdsys`

#### Description

This is an enumeration that specifies the coordinate system.
|value|description|
|:---:|:---|
|`-1`|`next` coordinate system|
|`0`|`base` coordinate system|
|`1`|`robot` coordinate system|
|`2`|`axis` coordinate system|
|`3`|`encoder` coordinate system|
|`4`|`user` coordinate system|

[__SOURCE](99-schema/cur_prog_cnt.md)
### `cur_prog_cnt`

#### Description
Sets the current program counter for the task.

#### request body
|key|type|description|
|:---|:---|:---|
|`pno`|int|Program number (if -1, keep current number)|
|`sno`|int|Step number (if -1, keep current number)|
|`fno`|int|Function number (if -1, keep current number)|
|`ext_sel`|int|`0` : Internal selection (prohibited in remote mode) <br> `1` : External selection (only allowed in remote mode)|

#### response body
|key|type|description|
|:---|:---|:---|
|`sno_new`|int|Newly moved step number|
|`fno_new`|int|Newly moved function number|
|`ln_new`|int|Newly moved line number (program header is 0, first statement is 1)|

[__SOURCE](99-schema/date_time.md)
### `date_time`

#### Description

Indicates system time-related information.
|value|type|description|
|:---:|:---|:---|
|"year"|`int`|Year of current system|
|"mon"|`int`|Month of current system|
|"day"|`int`|Day of current system|
|"hour"|`int`|Hour of current system|
|"min"|`int`|Minute of current system|
|"sec"|`int`|Second of current system|

[__SOURCE](99-schema/file_info.md)
### `file_info`

#### Description

This parameter is returned when requesting file information.

|key|type|description|
|:---:|:---|:---|
|fname|`str`|file name|
|size|`int`|file size(B, Byte)|
|year|`int`| `year` the file was modified |
|month|`int`| `month` the file was modified |
|mday|`int`| `day` the file was modified |
|wday|`int`| `Day of the week` on which the file was modified (0: Sun, 1: Mon, 2: Tue, ...) |
|hour|`int`| `hour` the file was modified |
|min|`int`| `minute` the file was modified |
|sec|`int`| `second` the file was modified |
|is_dir|`bool`| Check if current file is a directory |
|readonly|`bool`| Check if the file is read-only |

[__SOURCE](99-schema/jobs_info.md)
### `jobs_info`

#### Description

This is a job file information parameter.

|key|type|description|
|:---:|:---|:---|
|fname|`str`|name of job file|
|job_comment|`str`|comment|
|n_step|`int`|number of steps|
|n_total_ax|`int`|number of axes|
|n_aux_ax|`int`|Number of additional axes|

[__SOURCE](99-schema/mechinfo.md)
### `mechinfo`

#### Description

Mechanism info
Celebrate with a bit-field which activities are used.

- bit 0 : M0
- bit 1 : M1
- bit 2 : M2
- bit 3 : M3
- bit 4 : M4
- bit 5 : M5
- bit 6 : M6
- bit 7 : M7

#### Example

```python
0x13 = 0b00010011 = M4 | M1 | M0
# Specify mechanisms M0, M1, and M4.
```

[__SOURCE](99-schema/op_cnd.md)
### `op_cnd`

#### Description
op_cnd (operation condition) : value of `Condition setting`  
You can check the values when you press the `Condition setting` button in TP.  

<br>

|key|value|description|
|:---|:---|:---|
|playback_mode| `1` : 1 cycle <br> `2` : repeat|Automatic operation cycle mode|
|step_goback_max_spd|`10` ~ `250` (mm/sec)|Maximum speed when stepping forward/reverse|
|step_go_func_ex|`0` : invalid <br> `1` : valid <br> `2` : I ON (=DI signal)|Function execution when advancing step|
|func_reexe_on_trace| `0` : invalid <br> `1` : valid |After stepping backwards, re-execute the function when moving forward|
|path_recov_confirm|`0` : invalid <br> `1` : valid|Path recovery when stepping forward/backward|
|playback_spd_rate|`1` ~ `100` (%)|Automatic operation speed ratio|
|robot_lock|`0` : invalid <br> `1` : valid |Robot Lock|
|intp_base|`0` : robot tool <br> `1` : stationary tool|Interpolation criteria|
|ucrd_num|`0` ~ `20`|Specify user coordinate system|
|plc_mode|`0` : Off -> Stop <br> `1` : Stop -> Remote Stop <br> `2` : Remote Stop -> Remote Stop <br> `3` : Remote Run -> Remote Stop <br> `4` : Run -> Off|PLC operation mode|

<br>

#### Example

```python
{
    "_type": "CondGrp",
    "playback_mode": 2,
    "step_goback_max_spd": 130,
    "step_go_func_ex": 0,
    "func_reexe_on_trace": 2,
    "path_recov_confirm": 0,
    "playback_spd_rate": 80,
    "robot_lock": 1,
    "intp_base": 1,
    "ucrd_num": 10,
    "plc_mode": 4
}
```

[__SOURCE](99-schema/pose.md)
### `Pose`

#### Description

Pose Data.

|key|description|
|:---|:---|
|x|X position (mm)|
|y|Y position (mm)|
|z|Z position (mm)|
|rx|RX Angle (deg.)|
|ry|RY Angle (deg.)|
|rz|RZ Angle (deg.)|
|j1~j16|1~16 axis values(mm or deg.)|
|crd|[Coordinate system](./crdsys.md)|
|mechinfo|[Mechanism information](./mechinfo.md)|
|nsync|Number of sensor synchronization values (0~2)|
|sync|Sensor synchronization value (string). e.g. `"sync(220.5,195.3)"`|

[__SOURCE](99-schema/tool_data.md)
### `tool_data`

#### Description

Robot's tool data.

|key|description|
|:---:|:---|
|`x`|X position (mm)|
|`y`|Y position (mm)|
|`z`|Z position (mm)|
|`rx`|RX Angle (deg.)|
|`ry`|RY Angle (deg.)|
|`rz`|RZ Angle (deg.)|
|`mass`|weight (kg.)|
|`cx`|Center of gravity at X position (mm)|
|`cy`|Center of gravity at Y position (mm)|
|`cz`|Center of gravity at Z position (mm)|
|`ixx`| inertial X (kgm2)|
|`iyy`| inertial Y (kgm2)|
|`izz`| inertial Z (kgm2)|
|`mass_esti`|Load estimate weight (kg.)|


[__SOURCE](99-schema/robotlang.md)
### CLI Robot Language Commands

#### Description

This is a list of robot language commands that can be executed from the ${cont_model} controller console.  

|option|description|example|
|:---|:---|:---|
|`reinit`| Executes the robot language restart command. |rl.reinit|
|`i`| Inserts robot language commands into the job file. |rl.i \<cmdline><br>rl.i move P,spd=500mm/sec,accu=4,tool=0  [10, 90, 0, 0, 0, 0,0,0]<br>rl.i end|
|`start`|Executes the robot language when the `motor is on` and in `remote mode`.|rl.start|
|`stop`|Performs `external stop` when the robot language is currently running.|rl.stop|
|`exit`|Terminates the currently running robot language.|rl.exit|
