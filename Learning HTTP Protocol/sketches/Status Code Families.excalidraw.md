---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
Status code families: the first digit says what happened ^t0000011

4xx = the client should change the request   ·   5xx = the server (or something behind it) failed ^t000001c

1xx
Informational ^84S5jIc1

100 Continue
  go ahead, send the body
101 Switching Protocols
  e.g. HTTP -> WebSocket ^xLJjBict

2xx
Success ^x57Y3c5w

200 OK
201 Created
  after a POST
204 No Content
  DELETE, preflight ^nRpQgwXJ

3xx
Redirection ^43ANVj77

301 Moved Permanently
  use the new URL
302 Found
  temporary redirect
304 Not Modified
  use your cached copy ^p3kZZl4A

4xx
Client error ^blV7vY7A

400 Bad Request
401 Unauthorized
  not logged in / bad token
403 Forbidden
  logged in, not allowed
404 Not Found
405 Method Not Allowed
409 Conflict
429 Too Many Requests ^ZQ3VZprk

5xx
Server error ^YSgy3c2E

500 Internal Server Error
501 Not Implemented
502 Bad Gateway
  proxy got a bad reply
503 Service Unavailable
504 Gateway Timeout
  proxy got no reply in time ^om06Dwt0

%%
## Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.30.0",
	"elements": [
		{
			"id": "t0000011",
			"type": "text",
			"x": 0,
			"y": 0,
			"width": 721.3447265625,
			"height": 32.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "a0",
			"roundness": null,
			"seed": 334214075,
			"version": 2,
			"versionNonce": 1974365051,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065671974,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "Status code families: the first digit says what happened",
			"fontSize": 26,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "Status code families: the first digit says what happened",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "Status code families: the first digit says what happened"
		},
		{
			"id": "b0000012",
			"type": "rectangle",
			"x": 0,
			"y": 55,
			"width": 235,
			"height": 75,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#e9ecef",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "a1",
			"roundness": {
				"type": 3
			},
			"seed": 950450549,
			"version": 2,
			"versionNonce": 1398562229,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "84S5jIc1"
				}
			],
			"updated": 1797065671975,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b0000013",
			"type": "rectangle",
			"x": 0,
			"y": 145,
			"width": 235,
			"height": 235,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "a2",
			"roundness": {
				"type": 3
			},
			"seed": 357794907,
			"version": 2,
			"versionNonce": 1701397531,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "xLJjBict"
				}
			],
			"updated": 1797065671975,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b0000014",
			"type": "rectangle",
			"x": 250,
			"y": 55,
			"width": 235,
			"height": 75,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#b2f2bb",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "a3",
			"roundness": {
				"type": 3
			},
			"seed": 1054458581,
			"version": 2,
			"versionNonce": 1943068437,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "x57Y3c5w"
				}
			],
			"updated": 1797065671975,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b0000015",
			"type": "rectangle",
			"x": 250,
			"y": 145,
			"width": 235,
			"height": 235,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "a4",
			"roundness": {
				"type": 3
			},
			"seed": 112738555,
			"version": 2,
			"versionNonce": 360712379,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "nRpQgwXJ"
				}
			],
			"updated": 1797065671975,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b0000016",
			"type": "rectangle",
			"x": 500,
			"y": 55,
			"width": 235,
			"height": 75,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#a5d8ff",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "a5",
			"roundness": {
				"type": 3
			},
			"seed": 279224373,
			"version": 2,
			"versionNonce": 149828725,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "43ANVj77"
				}
			],
			"updated": 1797065671975,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b0000017",
			"type": "rectangle",
			"x": 500,
			"y": 145,
			"width": 235,
			"height": 235,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "a6",
			"roundness": {
				"type": 3
			},
			"seed": 832334235,
			"version": 2,
			"versionNonce": 1804941659,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "p3kZZl4A"
				}
			],
			"updated": 1797065671975,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b0000018",
			"type": "rectangle",
			"x": 750,
			"y": 55,
			"width": 235,
			"height": 75,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffd8a8",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "a7",
			"roundness": {
				"type": 3
			},
			"seed": 334287253,
			"version": 2,
			"versionNonce": 779738581,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "blV7vY7A"
				}
			],
			"updated": 1797065671975,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b0000019",
			"type": "rectangle",
			"x": 750,
			"y": 145,
			"width": 235,
			"height": 235,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "a8",
			"roundness": {
				"type": 3
			},
			"seed": 187858491,
			"version": 2,
			"versionNonce": 1962628603,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "ZQ3VZprk"
				}
			],
			"updated": 1797065671975,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b000001a",
			"type": "rectangle",
			"x": 1000,
			"y": 55,
			"width": 235,
			"height": 75,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffc9c9",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "a9",
			"roundness": {
				"type": 3
			},
			"seed": 1441257205,
			"version": 2,
			"versionNonce": 1804163893,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "YSgy3c2E"
				}
			],
			"updated": 1797065671975,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b000001b",
			"type": "rectangle",
			"x": 1000,
			"y": 145,
			"width": 235,
			"height": 235,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "dashed",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "aA",
			"roundness": {
				"type": 3
			},
			"seed": 1046281947,
			"version": 2,
			"versionNonce": 1890901659,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "om06Dwt0"
				}
			],
			"updated": 1797065671975,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "t000001c",
			"type": "text",
			"x": 0,
			"y": 400,
			"width": 798.19921875,
			"height": 21.25,
			"angle": 0,
			"strokeColor": "#868e96",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "aB",
			"roundness": null,
			"seed": 555429973,
			"version": 2,
			"versionNonce": 1216490645,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065671975,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "4xx = the client should change the request   ·   5xx = the server (or something behind it) failed",
			"fontSize": 17,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "4xx = the client should change the request   ·   5xx = the server (or something behind it) failed",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "4xx = the client should change the request   ·   5xx = the server (or something behind it) failed"
		},
		{
			"id": "84S5jIc1",
			"type": "text",
			"x": 52.070068359375,
			"y": 67.5,
			"width": 130.85986328125,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "aC",
			"roundness": null,
			"seed": 427053883,
			"version": 3,
			"versionNonce": 925537659,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065671977,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "1xx\nInformational",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b0000012",
			"originalText": "1xx\nInformational",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "1xx\nInformational"
		},
		{
			"id": "xLJjBict",
			"type": "text",
			"x": 5,
			"y": 150,
			"width": 192.4663543701172,
			"height": 75,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "aD",
			"roundness": null,
			"seed": 798766043,
			"version": 3,
			"versionNonce": 378524597,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065671977,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "100 Continue\n  go ahead, send the body\n101 Switching Protocols\n  e.g. HTTP -> WebSocket",
			"fontSize": 15,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": "b0000013",
			"originalText": "100 Continue\n  go ahead, send the body\n101 Switching Protocols\n  e.g. HTTP -> WebSocket",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "100 Continue\n  go ahead, send the body\n101 Switching Protocols\n  e.g. HTTP -> WebSocket"
		},
		{
			"id": "x57Y3c5w",
			"type": "text",
			"x": 329.4900436401367,
			"y": 67.5,
			"width": 76.01991271972656,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "aE",
			"roundness": null,
			"seed": 1128202363,
			"version": 3,
			"versionNonce": 969944603,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065671977,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "2xx\nSuccess",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b0000014",
			"originalText": "2xx\nSuccess",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "2xx\nSuccess"
		},
		{
			"id": "nRpQgwXJ",
			"type": "text",
			"x": 255,
			"y": 150,
			"width": 147.9760284423828,
			"height": 93.75,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "aF",
			"roundness": null,
			"seed": 1042233627,
			"version": 3,
			"versionNonce": 757437717,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065671977,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "200 OK\n201 Created\n  after a POST\n204 No Content\n  DELETE, preflight",
			"fontSize": 15,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": "b0000015",
			"originalText": "200 OK\n201 Created\n  after a POST\n204 No Content\n  DELETE, preflight",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "200 OK\n201 Created\n  after a POST\n204 No Content\n  DELETE, preflight"
		},
		{
			"id": "43ANVj77",
			"type": "text",
			"x": 562.7200622558594,
			"y": 67.5,
			"width": 109.55987548828125,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "aG",
			"roundness": null,
			"seed": 766467515,
			"version": 3,
			"versionNonce": 1366930107,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065671977,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "3xx\nRedirection",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b0000016",
			"originalText": "3xx\nRedirection",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "3xx\nRedirection"
		},
		{
			"id": "p3kZZl4A",
			"type": "text",
			"x": 505,
			"y": 150,
			"width": 169.27621459960938,
			"height": 112.5,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "aH",
			"roundness": null,
			"seed": 1293020763,
			"version": 3,
			"versionNonce": 1648110197,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065671977,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "301 Moved Permanently\n  use the new URL\n302 Found\n  temporary redirect\n304 Not Modified\n  use your cached copy",
			"fontSize": 15,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": "b0000017",
			"originalText": "301 Moved Permanently\n  use the new URL\n302 Found\n  temporary redirect\n304 Not Modified\n  use your cached copy",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "301 Moved Permanently\n  use the new URL\n302 Found\n  temporary redirect\n304 Not Modified\n  use your cached copy"
		},
		{
			"id": "blV7vY7A",
			"type": "text",
			"x": 812.6300582885742,
			"y": 67.5,
			"width": 109.73988342285156,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "aI",
			"roundness": null,
			"seed": 1327065851,
			"version": 3,
			"versionNonce": 248095579,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065671977,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "4xx\nClient error",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b0000018",
			"originalText": "4xx\nClient error",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "4xx\nClient error"
		},
		{
			"id": "ZQ3VZprk",
			"type": "text",
			"x": 755,
			"y": 150,
			"width": 200.5814208984375,
			"height": 168.75,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "aJ",
			"roundness": null,
			"seed": 1749570459,
			"version": 3,
			"versionNonce": 1452872661,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065671977,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "400 Bad Request\n401 Unauthorized\n  not logged in / bad token\n403 Forbidden\n  logged in, not allowed\n404 Not Found\n405 Method Not Allowed\n409 Conflict\n429 Too Many Requests",
			"fontSize": 15,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": "b0000019",
			"originalText": "400 Bad Request\n401 Unauthorized\n  not logged in / bad token\n403 Forbidden\n  logged in, not allowed\n404 Not Found\n405 Method Not Allowed\n409 Conflict\n429 Too Many Requests",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "400 Bad Request\n401 Unauthorized\n  not logged in / bad token\n403 Forbidden\n  logged in, not allowed\n404 Not Found\n405 Method Not Allowed\n409 Conflict\n429 Too Many Requests"
		},
		{
			"id": "YSgy3c2E",
			"type": "text",
			"x": 1059.3200607299805,
			"y": 67.5,
			"width": 116.35987854003906,
			"height": 50,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "aK",
			"roundness": null,
			"seed": 416360507,
			"version": 3,
			"versionNonce": 1242726395,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065671977,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "5xx\nServer error",
			"fontSize": 20,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b000001a",
			"originalText": "5xx\nServer error",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "5xx\nServer error"
		},
		{
			"id": "om06Dwt0",
			"type": "text",
			"x": 1005,
			"y": 150,
			"width": 199.08140563964844,
			"height": 131.25,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "aL",
			"roundness": null,
			"seed": 915826907,
			"version": 3,
			"versionNonce": 1985073461,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065671977,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "500 Internal Server Error\n501 Not Implemented\n502 Bad Gateway\n  proxy got a bad reply\n503 Service Unavailable\n504 Gateway Timeout\n  proxy got no reply in time",
			"fontSize": 15,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": "b000001b",
			"originalText": "500 Internal Server Error\n501 Not Implemented\n502 Bad Gateway\n  proxy got a bad reply\n503 Service Unavailable\n504 Gateway Timeout\n  proxy got no reply in time",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "500 Internal Server Error\n501 Not Implemented\n502 Bad Gateway\n  proxy got a bad reply\n503 Service Unavailable\n504 Gateway Timeout\n  proxy got no reply in time"
		}
	],
	"appState": {
		"theme": "dark",
		"viewBackgroundColor": "#ffffff",
		"currentItemFontFamily": 5,
		"currentItemStrokeColor": "#1e1e1e",
		"currentItemBackgroundColor": "transparent",
		"gridSize": null,
		"gridStep": 5,
		"gridModeEnabled": false
	},
	"files": {}
}
```
%%