---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
The life of one HTTP request (topic numbers in brackets) ^t0000074

HTTP itself changed over time: 1.0 -> 1.1 -> 2 -> 3 [02] ^t000007e

Client
(browser, app) ^OhbVrpoi

Server
(stateless) [01] ^VgRV5IfL

REQUEST  [03]
method [05] + path + headers [04] + body
Cross-origin from a browser? CORS preflight first [06]
Upload big files as multipart [11] ^BcbfnoGM

RESPONSE  [03]
status code [07] + headers + body
caching [08] · negotiation & compression [09]
large bodies streamed in chunks [11] ^bJmTPSIA

one TCP connection (+TLS for HTTPS [12]), reused via keep-alive [10] ^oCLrZ3aW

%%
## Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.30.0",
	"elements": [
		{
			"id": "t0000074",
			"type": "text",
			"x": 0,
			"y": 0,
			"width": 740.11669921875,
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
			"seed": 1260682778,
			"version": 2,
			"versionNonce": 1671001286,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065646468,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "The life of one HTTP request (topic numbers in brackets)",
			"fontSize": 26,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "The life of one HTTP request (topic numbers in brackets)",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "The life of one HTTP request (topic numbers in brackets)"
		},
		{
			"id": "b0000075",
			"type": "rectangle",
			"x": 0,
			"y": 120,
			"width": 160,
			"height": 190,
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
			"index": "a1",
			"roundness": {
				"type": 3
			},
			"seed": 1174243462,
			"version": 4,
			"versionNonce": 426323782,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "OhbVrpoi"
				},
				{
					"id": "a000007a",
					"type": "arrow"
				},
				{
					"id": "a000007d",
					"type": "arrow"
				}
			],
			"updated": 1797065646470,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b0000076",
			"type": "rectangle",
			"x": 860,
			"y": 120,
			"width": 160,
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
			"index": "a2",
			"roundness": {
				"type": 3
			},
			"seed": 1222748890,
			"version": 4,
			"versionNonce": 2123057542,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "VgRV5IfL"
				},
				{
					"id": "a000007b",
					"type": "arrow"
				},
				{
					"id": "a000007c",
					"type": "arrow"
				}
			],
			"updated": 1797065646470,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b0000077",
			"type": "rectangle",
			"x": 230,
			"y": 60,
			"width": 560,
			"height": 110,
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
			"index": "a3",
			"roundness": {
				"type": 3
			},
			"seed": 1871087558,
			"version": 4,
			"versionNonce": 42717958,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "BcbfnoGM"
				},
				{
					"id": "a000007a",
					"type": "arrow"
				},
				{
					"id": "a000007b",
					"type": "arrow"
				}
			],
			"updated": 1797065646470,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b0000078",
			"type": "rectangle",
			"x": 230,
			"y": 260,
			"width": 560,
			"height": 110,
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
			"index": "a4",
			"roundness": {
				"type": 3
			},
			"seed": 400244634,
			"version": 4,
			"versionNonce": 83828742,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "bJmTPSIA"
				},
				{
					"id": "a000007c",
					"type": "arrow"
				},
				{
					"id": "a000007d",
					"type": "arrow"
				}
			],
			"updated": 1797065646470,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b0000079",
			"type": "rectangle",
			"x": 230,
			"y": 190,
			"width": 560,
			"height": 50,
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
			"index": "a5",
			"roundness": {
				"type": 3
			},
			"seed": 1445830406,
			"version": 2,
			"versionNonce": 1485915162,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "oCLrZ3aW"
				}
			],
			"updated": 1797065646468,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "a000007a",
			"type": "arrow",
			"x": 162,
			"y": 150,
			"width": 66,
			"height": 35,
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
			"index": "a6",
			"roundness": null,
			"seed": 608451674,
			"version": 4,
			"versionNonce": 1606661850,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065646470,
			"link": null,
			"locked": false,
			"customData": null,
			"points": [
				[
					0.5,
					-0.5
				],
				[
					65.5,
					-34.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b0000075",
				"focus": -0.15656008820286665,
				"gap": 2.0312114045849516
			},
			"endBinding": {
				"elementId": "b0000077",
				"focus": 0.734921816827997,
				"gap": 2
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "a000007b",
			"type": "arrow",
			"x": 792,
			"y": 115,
			"width": 66,
			"height": 35,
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
			"index": "a7",
			"roundness": null,
			"seed": 1584385606,
			"version": 4,
			"versionNonce": 454248538,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065646470,
			"link": null,
			"locked": false,
			"customData": null,
			"points": [
				[
					0.5,
					0.5
				],
				[
					65.5,
					34.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b0000077",
				"focus": -0.7349218168279972,
				"gap": 2
			},
			"endBinding": {
				"elementId": "b0000076",
				"focus": 0.15656008820286574,
				"gap": 2.0312114045848375
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "a000007c",
			"type": "arrow",
			"x": 858,
			"y": 280,
			"width": 66,
			"height": 35,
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
			"seed": 1542431002,
			"version": 4,
			"versionNonce": 2043443674,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065646470,
			"link": null,
			"locked": false,
			"customData": null,
			"points": [
				[
					-0.5,
					0.5
				],
				[
					-65.5,
					34.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b0000076",
				"focus": -0.15656008820286726,
				"gap": 2.0312114045848393
			},
			"endBinding": {
				"elementId": "b0000078",
				"focus": 0.7349218168279972,
				"gap": 2
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "a000007d",
			"type": "arrow",
			"x": 228,
			"y": 315,
			"width": 66,
			"height": 35,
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
			"index": "a9",
			"roundness": null,
			"seed": 1428821382,
			"version": 4,
			"versionNonce": 638012250,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065646470,
			"link": null,
			"locked": false,
			"customData": null,
			"points": [
				[
					-0.5,
					-0.5
				],
				[
					-65.5,
					-34.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b0000078",
				"focus": -0.7349218168279968,
				"gap": 2
			},
			"endBinding": {
				"elementId": "b0000075",
				"focus": 0.15656008820286654,
				"gap": 2.0312114045849827
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "t000007e",
			"type": "text",
			"x": 0,
			"y": 395,
			"width": 440.89691162109375,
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
			"index": "aA",
			"roundness": null,
			"seed": 2052091354,
			"version": 2,
			"versionNonce": 217692422,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065646468,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "HTTP itself changed over time: 1.0 -> 1.1 -> 2 -> 3 [02]",
			"fontSize": 16,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "HTTP itself changed over time: 1.0 -> 1.1 -> 2 -> 3 [02]",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "HTTP itself changed over time: 1.0 -> 1.1 -> 2 -> 3 [02]"
		},
		{
			"id": "OhbVrpoi",
			"type": "text",
			"x": 18.422378540039062,
			"y": 192.5,
			"width": 123.15524291992188,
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
			"index": "aB",
			"roundness": null,
			"seed": 593412698,
			"version": 3,
			"versionNonce": 1886965786,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065646471,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "Client\n(browser, app)",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b0000075",
			"originalText": "Client\n(browser, app)",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "Client\n(browser, app)"
		},
		{
			"id": "VgRV5IfL",
			"type": "text",
			"x": 869.2334442138672,
			"y": 192.5,
			"width": 141.53311157226562,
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
			"index": "aC",
			"roundness": null,
			"seed": 1640589082,
			"version": 3,
			"versionNonce": 206526086,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065646471,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "Server\n(stateless) [01]",
			"fontSize": 18,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b0000076",
			"originalText": "Server\n(stateless) [01]",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "Server\n(stateless) [01]"
		},
		{
			"id": "BcbfnoGM",
			"type": "text",
			"x": 308.713623046875,
			"y": 77.5,
			"width": 402.57275390625,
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
			"seed": 1828811738,
			"version": 3,
			"versionNonce": 601603290,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065646471,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "REQUEST  [03]\nmethod [05] + path + headers [04] + body\nCross-origin from a browser? CORS preflight first [06]\nUpload big files as multipart [11]",
			"fontSize": 15,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b0000077",
			"originalText": "REQUEST  [03]\nmethod [05] + path + headers [04] + body\nCross-origin from a browser? CORS preflight first [06]\nUpload big files as multipart [11]",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "REQUEST  [03]\nmethod [05] + path + headers [04] + body\nCross-origin from a browser? CORS preflight first [06]\nUpload big files as multipart [11]"
		},
		{
			"id": "bJmTPSIA",
			"type": "text",
			"x": 341.788818359375,
			"y": 277.5,
			"width": 336.42236328125,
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
			"index": "aE",
			"roundness": null,
			"seed": 387573914,
			"version": 3,
			"versionNonce": 1718523334,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065646471,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "RESPONSE  [03]\nstatus code [07] + headers + body\ncaching [08] · negotiation & compression [09]\nlarge bodies streamed in chunks [11]",
			"fontSize": 15,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b0000078",
			"originalText": "RESPONSE  [03]\nstatus code [07] + headers + body\ncaching [08] · negotiation & compression [09]\nlarge bodies streamed in chunks [11]",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "RESPONSE  [03]\nstatus code [07] + headers + body\ncaching [08] · negotiation & compression [09]\nlarge bodies streamed in chunks [11]"
		},
		{
			"id": "oCLrZ3aW",
			"type": "text",
			"x": 264.79095458984375,
			"y": 206.25,
			"width": 490.4180908203125,
			"height": 17.5,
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
			"seed": 2009449818,
			"version": 3,
			"versionNonce": 1841500570,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065646471,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "one TCP connection (+TLS for HTTPS [12]), reused via keep-alive [10]",
			"fontSize": 14,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b0000079",
			"originalText": "one TCP connection (+TLS for HTTPS [12]), reused via keep-alive [10]",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "one TCP connection (+TLS for HTTPS [12]), reused via keep-alive [10]"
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