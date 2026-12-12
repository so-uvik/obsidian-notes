---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
origin = scheme + host + port
https://example.com  vs
https://api.example.com
-> different origins ^t0000003

yes ^t0000007

no (cross-origin) ^t000000a

all true ^t000000e

any false (PUT, JSON body,
Authorization header...) ^t0000010

CORS is enforced by the BROWSER. curl, Postman and server-to-server calls ignore it. ^t0000011

JavaScript on example.com calls
fetch('https://api.example.com/...') ^iqh4gVJj

Same
origin? ^rsMnTvnR

No CORS checks.
Request goes out normally. ^O2qGFq56

Is it a SIMPLE request? (all must be true)
- method is GET, POST or HEAD
- only CORS-safelisted headers (no Authorization, no X-Custom-...)
- Content-Type is form-urlencoded, multipart/form-data or text/plain ^2dfOB1rc

SIMPLE FLOW

1. Browser adds  Origin: https://example.com
2. Sends the real request straight away
3. Response must carry
   Access-Control-Allow-Origin: https://example.com  (or *)
4. Header missing or wrong -> browser blocks the response ^avXiOqkV

PREFLIGHT FLOW

1. Browser first sends OPTIONS with
   Access-Control-Request-Method / -Request-Headers
2. Server replies 204 + Allow-Origin, Allow-Methods,
   Allow-Headers, Max-Age
3. Every check passes -> browser sends the real request
4. Any check fails -> the real request is never sent ^CJTBJahe

%%
## Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.30.0",
	"elements": [
		{
			"id": "b0000001",
			"type": "rectangle",
			"x": 280,
			"y": 0,
			"width": 400,
			"height": 72,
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
			"index": "a0",
			"roundness": {
				"type": 3
			},
			"seed": 814317441,
			"version": 3,
			"versionNonce": 790723951,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "iqh4gVJj"
				},
				{
					"id": "a0000004",
					"type": "arrow"
				}
			],
			"updated": 1797065681735,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b0000002",
			"type": "diamond",
			"x": 330,
			"y": 110,
			"width": 300,
			"height": 140,
			"angle": 0,
			"strokeColor": "#1e1e1e",
			"backgroundColor": "#ffec99",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "a1",
			"roundness": null,
			"seed": 376501519,
			"version": 5,
			"versionNonce": 905338415,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "rsMnTvnR"
				},
				{
					"id": "a0000004",
					"type": "arrow"
				},
				{
					"id": "a0000006",
					"type": "arrow"
				},
				{
					"id": "a0000009",
					"type": "arrow"
				}
			],
			"updated": 1797065681736,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "t0000003",
			"type": "text",
			"x": 20,
			"y": 150,
			"width": 215.95651245117188,
			"height": 75,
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
			"index": "a2",
			"roundness": null,
			"seed": 2098194273,
			"version": 2,
			"versionNonce": 1951145007,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681731,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "origin = scheme + host + port\nhttps://example.com  vs\nhttps://api.example.com\n-> different origins",
			"fontSize": 15,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "origin = scheme + host + port\nhttps://example.com  vs\nhttps://api.example.com\n-> different origins",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "origin = scheme + host + port\nhttps://example.com  vs\nhttps://api.example.com\n-> different origins"
		},
		{
			"id": "a0000004",
			"type": "arrow",
			"x": 480,
			"y": 74,
			"width": 0,
			"height": 39,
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
			"index": "a3",
			"roundness": null,
			"seed": 164461359,
			"version": 4,
			"versionNonce": 1808962817,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681735,
			"link": null,
			"locked": false,
			"customData": null,
			"points": [
				[
					0,
					0.5
				],
				[
					0,
					38.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b0000001",
				"focus": -0.0,
				"gap": 2
			},
			"endBinding": {
				"elementId": "b0000002",
				"focus": 0,
				"gap": 2.2893550334893247
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "b0000005",
			"type": "rectangle",
			"x": 720,
			"y": 145,
			"width": 260,
			"height": 72,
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
			"index": "a4",
			"roundness": {
				"type": 3
			},
			"seed": 1614697281,
			"version": 3,
			"versionNonce": 309054959,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "O2qGFq56"
				},
				{
					"id": "a0000006",
					"type": "arrow"
				}
			],
			"updated": 1797065681736,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "a0000006",
			"type": "arrow",
			"x": 632,
			"y": 181,
			"width": 86,
			"height": 0,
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
			"index": "a5",
			"roundness": null,
			"seed": 133446991,
			"version": 4,
			"versionNonce": 79906977,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681736,
			"link": null,
			"locked": false,
			"customData": null,
			"points": [
				[
					0.5,
					0
				],
				[
					85.5,
					0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b0000002",
				"focus": 0.014285714285714285,
				"gap": 2
			},
			"endBinding": {
				"elementId": "b0000005",
				"focus": -0.0,
				"gap": 2
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "t0000007",
			"type": "text",
			"x": 655,
			"y": 150,
			"width": 25.760040283203125,
			"height": 20,
			"angle": 0,
			"strokeColor": "#2f9e44",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "a6",
			"roundness": null,
			"seed": 1316242209,
			"version": 2,
			"versionNonce": 910695535,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681731,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "yes",
			"fontSize": 16,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "yes",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "yes"
		},
		{
			"id": "b0000008",
			"type": "rectangle",
			"x": 200,
			"y": 300,
			"width": 560,
			"height": 140,
			"angle": 0,
			"strokeColor": "#f08c00",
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
			"seed": 876460911,
			"version": 5,
			"versionNonce": 1331408623,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "2dfOB1rc"
				},
				{
					"id": "a0000009",
					"type": "arrow"
				},
				{
					"id": "a000000d",
					"type": "arrow"
				},
				{
					"id": "a000000f",
					"type": "arrow"
				}
			],
			"updated": 1797065681738,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "a0000009",
			"type": "arrow",
			"x": 480,
			"y": 252,
			"width": 0,
			"height": 46,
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
			"index": "a8",
			"roundness": null,
			"seed": 69285633,
			"version": 4,
			"versionNonce": 298393665,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681736,
			"link": null,
			"locked": false,
			"customData": null,
			"points": [
				[
					0,
					0.5
				],
				[
					0,
					45.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b0000002",
				"focus": -0.0,
				"gap": 2.2346964826334337
			},
			"endBinding": {
				"elementId": "b0000008",
				"focus": 0,
				"gap": 2
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "t000000a",
			"type": "text",
			"x": 500,
			"y": 262,
			"width": 127.72825622558594,
			"height": 20,
			"angle": 0,
			"strokeColor": "#e03131",
			"backgroundColor": "transparent",
			"fillStyle": "solid",
			"strokeWidth": 2,
			"strokeStyle": "solid",
			"roughness": 1,
			"opacity": 100,
			"groupIds": [],
			"frameId": null,
			"index": "a9",
			"roundness": null,
			"seed": 854750607,
			"version": 2,
			"versionNonce": 871300577,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681731,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "no (cross-origin)",
			"fontSize": 16,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "no (cross-origin)",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "no (cross-origin)"
		},
		{
			"id": "b000000b",
			"type": "rectangle",
			"x": 0,
			"y": 520,
			"width": 430,
			"height": 190,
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
			"index": "aA",
			"roundness": {
				"type": 3
			},
			"seed": 63221473,
			"version": 3,
			"versionNonce": 816488655,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "avXiOqkV"
				},
				{
					"id": "a000000d",
					"type": "arrow"
				}
			],
			"updated": 1797065681737,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b000000c",
			"type": "rectangle",
			"x": 520,
			"y": 520,
			"width": 460,
			"height": 210,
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
			"index": "aB",
			"roundness": {
				"type": 3
			},
			"seed": 189459375,
			"version": 3,
			"versionNonce": 755366159,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "CJTBJahe"
				},
				{
					"id": "a000000f",
					"type": "arrow"
				}
			],
			"updated": 1797065681738,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "a000000d",
			"type": "arrow",
			"x": 330,
			"y": 442,
			"width": 100,
			"height": 76,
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
			"seed": 1408117441,
			"version": 4,
			"versionNonce": 120223681,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681737,
			"link": null,
			"locked": false,
			"customData": null,
			"points": [
				[
					-0.5,
					0.5
				],
				[
					-99.5,
					75.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b0000008",
				"focus": 0.14851485148514856,
				"gap": 2
			},
			"endBinding": {
				"elementId": "b000000b",
				"focus": -0.3312693498452016,
				"gap": 2
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "t000000e",
			"type": "text",
			"x": 150,
			"y": 465,
			"width": 55.61610412597656,
			"height": 20,
			"angle": 0,
			"strokeColor": "#2f9e44",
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
			"seed": 1232051663,
			"version": 2,
			"versionNonce": 1415559585,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681731,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "all true",
			"fontSize": 16,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "all true",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "all true"
		},
		{
			"id": "a000000f",
			"type": "arrow",
			"x": 630,
			"y": 442,
			"width": 110,
			"height": 76,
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
			"seed": 2101160609,
			"version": 4,
			"versionNonce": 682507137,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681738,
			"link": null,
			"locked": false,
			"customData": null,
			"points": [
				[
					0.5,
					0.5
				],
				[
					109.5,
					75.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b0000008",
				"focus": -0.1200828157349897,
				"gap": 2
			},
			"endBinding": {
				"elementId": "b000000c",
				"focus": 0.3792628315535649,
				"gap": 2
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "t0000010",
			"type": "text",
			"x": 745,
			"y": 450,
			"width": 204.4514617919922,
			"height": 37.5,
			"angle": 0,
			"strokeColor": "#e03131",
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
			"seed": 1618545647,
			"version": 2,
			"versionNonce": 1515838849,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681731,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "any false (PUT, JSON body,\nAuthorization header...)",
			"fontSize": 15,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "any false (PUT, JSON body,\nAuthorization header...)",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "any false (PUT, JSON body,\nAuthorization header...)"
		},
		{
			"id": "t0000011",
			"type": "text",
			"x": 0,
			"y": 760,
			"width": 678.0333862304688,
			"height": 20,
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
			"index": "aG",
			"roundness": null,
			"seed": 1214328449,
			"version": 2,
			"versionNonce": 1994225423,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681731,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "CORS is enforced by the BROWSER. curl, Postman and server-to-server calls ignore it.",
			"fontSize": 16,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "CORS is enforced by the BROWSER. curl, Postman and server-to-server calls ignore it.",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "CORS is enforced by the BROWSER. curl, Postman and server-to-server calls ignore it."
		},
		{
			"id": "iqh4gVJj",
			"type": "text",
			"x": 340.03082275390625,
			"y": 14.75,
			"width": 279.9383544921875,
			"height": 42.5,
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
			"seed": 153388385,
			"version": 3,
			"versionNonce": 155001697,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681738,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "JavaScript on example.com calls\nfetch('https://api.example.com/...')",
			"fontSize": 17,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b0000001",
			"originalText": "JavaScript on example.com calls\nfetch('https://api.example.com/...')",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "JavaScript on example.com calls\nfetch('https://api.example.com/...')"
		},
		{
			"id": "rsMnTvnR",
			"type": "text",
			"x": 452.3971710205078,
			"y": 157.5,
			"width": 55.205657958984375,
			"height": 45,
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
			"seed": 2081370433,
			"version": 3,
			"versionNonce": 253886255,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681738,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "Same\norigin?",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b0000002",
			"originalText": "Same\norigin?",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "Same\norigin?"
		},
		{
			"id": "O2qGFq56",
			"type": "text",
			"x": 744.7197952270508,
			"y": 161,
			"width": 210.56040954589844,
			"height": 40,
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
			"seed": 1771719905,
			"version": 3,
			"versionNonce": 1801719617,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681738,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "No CORS checks.\nRequest goes out normally.",
			"fontSize": 16,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b0000005",
			"originalText": "No CORS checks.\nRequest goes out normally.",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "No CORS checks.\nRequest goes out normally."
		},
		{
			"id": "2dfOB1rc",
			"type": "text",
			"x": 205,
			"y": 332.5,
			"width": 509.59857177734375,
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
			"index": "aK",
			"roundness": null,
			"seed": 1970506881,
			"version": 3,
			"versionNonce": 2014855503,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681738,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "Is it a SIMPLE request? (all must be true)\n- method is GET, POST or HEAD\n- only CORS-safelisted headers (no Authorization, no X-Custom-...)\n- Content-Type is form-urlencoded, multipart/form-data or text/plain",
			"fontSize": 15,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "b0000008",
			"originalText": "Is it a SIMPLE request? (all must be true)\n- method is GET, POST or HEAD\n- only CORS-safelisted headers (no Authorization, no X-Custom-...)\n- Content-Type is form-urlencoded, multipart/form-data or text/plain",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "Is it a SIMPLE request? (all must be true)\n- method is GET, POST or HEAD\n- only CORS-safelisted headers (no Authorization, no X-Custom-...)\n- Content-Type is form-urlencoded, multipart/form-data or text/plain"
		},
		{
			"id": "avXiOqkV",
			"type": "text",
			"x": 5,
			"y": 553.75,
			"width": 397.0384521484375,
			"height": 122.5,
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
			"seed": 2132635681,
			"version": 3,
			"versionNonce": 1703051041,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681738,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "SIMPLE FLOW\n\n1. Browser adds  Origin: https://example.com\n2. Sends the real request straight away\n3. Response must carry\n   Access-Control-Allow-Origin: https://example.com  (or *)\n4. Header missing or wrong -> browser blocks the response",
			"fontSize": 14,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "b000000b",
			"originalText": "SIMPLE FLOW\n\n1. Browser adds  Origin: https://example.com\n2. Sends the real request straight away\n3. Response must carry\n   Access-Control-Allow-Origin: https://example.com  (or *)\n4. Header missing or wrong -> browser blocks the response",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "SIMPLE FLOW\n\n1. Browser adds  Origin: https://example.com\n2. Sends the real request straight away\n3. Response must carry\n   Access-Control-Allow-Origin: https://example.com  (or *)\n4. Header missing or wrong -> browser blocks the response"
		},
		{
			"id": "CJTBJahe",
			"type": "text",
			"x": 525,
			"y": 555,
			"width": 386.67852783203125,
			"height": 140,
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
			"index": "aM",
			"roundness": null,
			"seed": 18662401,
			"version": 3,
			"versionNonce": 155271023,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065681738,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "PREFLIGHT FLOW\n\n1. Browser first sends OPTIONS with\n   Access-Control-Request-Method / -Request-Headers\n2. Server replies 204 + Allow-Origin, Allow-Methods,\n   Allow-Headers, Max-Age\n3. Every check passes -> browser sends the real request\n4. Any check fails -> the real request is never sent",
			"fontSize": 14,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "b000000c",
			"originalText": "PREFLIGHT FLOW\n\n1. Browser first sends OPTIONS with\n   Access-Control-Request-Method / -Request-Headers\n2. Server replies 204 + Allow-Origin, Allow-Methods,\n   Allow-Headers, Max-Age\n3. Every check passes -> browser sends the real request\n4. Any check fails -> the real request is never sent",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "PREFLIGHT FLOW\n\n1. Browser first sends OPTIONS with\n   Access-Control-Request-Method / -Request-Headers\n2. Server replies 204 + Allow-Origin, Allow-Methods,\n   Allow-Headers, Max-Age\n3. Every check passes -> browser sends the real request\n4. Any check fails -> the real request is never sent"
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