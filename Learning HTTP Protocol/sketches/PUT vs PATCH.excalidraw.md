---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
PUT vs PATCH on the same user ^t0000088

current state ^t000008a

PATCH = partial update
only city changes ^t0000093

PUT = full replacement
fields you leave out
are gone ^t0000094

user 42
{
  name: "Souvik",
  email: "s@x.dev",
  city: "Kolkata"
} ^eaDNKgeI

PATCH /users/42
{ city: "Pune" } ^nGqi7w4e

PUT /users/42
{ city: "Pune" } ^4pxskC1I

{
  name: "Souvik",
  email: "s@x.dev",
  city: "Pune"
} ^TtNZPHaQ

{
  city: "Pune"
} ^0Jt7Qg84

%%
## Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.30.0",
	"elements": [
		{
			"id": "t0000088",
			"type": "text",
			"x": 0,
			"y": -70,
			"width": 421.40838623046875,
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
			"seed": 366227948,
			"version": 2,
			"versionNonce": 19530708,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065538950,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "PUT vs PATCH on the same user",
			"fontSize": 26,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "PUT vs PATCH on the same user",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "PUT vs PATCH on the same user"
		},
		{
			"id": "b0000089",
			"type": "rectangle",
			"x": 0,
			"y": 40,
			"width": 250,
			"height": 150,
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
			"seed": 103887572,
			"version": 4,
			"versionNonce": 855205332,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "eaDNKgeI"
				},
				{
					"id": "a000008d",
					"type": "arrow"
				},
				{
					"id": "a000008e",
					"type": "arrow"
				}
			],
			"updated": 1797065538952,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "t000008a",
			"type": "text",
			"x": 0,
			"y": 200,
			"width": 99.51069641113281,
			"height": 18.75,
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
			"seed": 382669932,
			"version": 2,
			"versionNonce": 1986160980,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065538950,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "current state",
			"fontSize": 15,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "current state",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "current state"
		},
		{
			"id": "b000008b",
			"type": "rectangle",
			"x": 330,
			"y": 0,
			"width": 250,
			"height": 64,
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
			"seed": 1353431124,
			"version": 4,
			"versionNonce": 1153293268,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "nGqi7w4e"
				},
				{
					"id": "a000008d",
					"type": "arrow"
				},
				{
					"id": "a0000091",
					"type": "arrow"
				}
			],
			"updated": 1797065538953,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b000008c",
			"type": "rectangle",
			"x": 330,
			"y": 200,
			"width": 250,
			"height": 64,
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
			"index": "a4",
			"roundness": {
				"type": 3
			},
			"seed": 726247148,
			"version": 4,
			"versionNonce": 1693447892,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "4pxskC1I"
				},
				{
					"id": "a000008e",
					"type": "arrow"
				},
				{
					"id": "a0000092",
					"type": "arrow"
				}
			],
			"updated": 1797065538953,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "a000008d",
			"type": "arrow",
			"x": 252,
			"y": 90,
			"width": 76,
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
			"index": "a5",
			"roundness": null,
			"seed": 1153011156,
			"version": 4,
			"versionNonce": 1373813868,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065538952,
			"link": null,
			"locked": false,
			"customData": null,
			"points": [
				[
					0.5,
					-0.5
				],
				[
					75.5,
					-49.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b0000089",
				"focus": 0.37238493723849386,
				"gap": 2
			},
			"endBinding": {
				"elementId": "b000008b",
				"focus": 0.6613683483068417,
				"gap": 2
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "a000008e",
			"type": "arrow",
			"x": 252,
			"y": 150,
			"width": 76,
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
			"index": "a6",
			"roundness": null,
			"seed": 667806060,
			"version": 4,
			"versionNonce": 538415468,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065538952,
			"link": null,
			"locked": false,
			"customData": null,
			"points": [
				[
					0.5,
					0.5
				],
				[
					75.5,
					74.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b0000089",
				"focus": -0.4553897180762854,
				"gap": 2
			},
			"endBinding": {
				"elementId": "b000008c",
				"focus": -0.7616668078258653,
				"gap": 2
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "b000008f",
			"type": "rectangle",
			"x": 660,
			"y": -20,
			"width": 270,
			"height": 130,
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
			"index": "a7",
			"roundness": {
				"type": 3
			},
			"seed": 1936765780,
			"version": 3,
			"versionNonce": 1237008724,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "TtNZPHaQ"
				},
				{
					"id": "a0000091",
					"type": "arrow"
				}
			],
			"updated": 1797065538953,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b0000090",
			"type": "rectangle",
			"x": 660,
			"y": 185,
			"width": 270,
			"height": 90,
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
			"index": "a8",
			"roundness": {
				"type": 3
			},
			"seed": 1067834348,
			"version": 3,
			"versionNonce": 1928461396,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "0Jt7Qg84"
				},
				{
					"id": "a0000092",
					"type": "arrow"
				}
			],
			"updated": 1797065538953,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "a0000091",
			"type": "arrow",
			"x": 582,
			"y": 32,
			"width": 76,
			"height": 8,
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
			"seed": 1529293012,
			"version": 4,
			"versionNonce": 1400732524,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065538953,
			"link": null,
			"locked": false,
			"customData": null,
			"points": [
				[
					0.5,
					0.5
				],
				[
					75.5,
					7.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b000008b",
				"focus": -0.2960372960372965,
				"gap": 2
			},
			"endBinding": {
				"elementId": "b000008f",
				"focus": -0.1189368770764119,
				"gap": 2
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "a0000092",
			"type": "arrow",
			"x": 582,
			"y": 232,
			"width": 76,
			"height": 2,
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
			"index": "aA",
			"roundness": null,
			"seed": 752582252,
			"version": 4,
			"versionNonce": 458133612,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065538953,
			"link": null,
			"locked": false,
			"customData": null,
			"points": [
				[
					0.5,
					-0.5
				],
				[
					75.5,
					-1.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b000008c",
				"focus": 0.0947054436987322,
				"gap": 2
			},
			"endBinding": {
				"elementId": "b0000090",
				"focus": 0.07425474254742533,
				"gap": 2
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "t0000093",
			"type": "text",
			"x": 960,
			"y": 10,
			"width": 196.7235565185547,
			"height": 42.5,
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
			"index": "aB",
			"roundness": null,
			"seed": 1064496724,
			"version": 2,
			"versionNonce": 1146761196,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065538950,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "PATCH = partial update\nonly city changes",
			"fontSize": 17,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "PATCH = partial update\nonly city changes",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "PATCH = partial update\nonly city changes"
		},
		{
			"id": "t0000094",
			"type": "text",
			"x": 960,
			"y": 200,
			"width": 188.9886016845703,
			"height": 63.75,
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
			"index": "aC",
			"roundness": null,
			"seed": 1480118508,
			"version": 2,
			"versionNonce": 1771181268,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065538950,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "PUT = full replacement\nfields you leave out\nare gone",
			"fontSize": 17,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "PUT = full replacement\nfields you leave out\nare gone",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "PUT = full replacement\nfields you leave out\nare gone"
		},
		{
			"id": "eaDNKgeI",
			"type": "text",
			"x": 5,
			"y": 61,
			"width": 166.9921875,
			"height": 108,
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
			"seed": 1071993452,
			"version": 3,
			"versionNonce": 1786356460,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065538953,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "user 42\n{\n  name: \"Souvik\",\n  email: \"s@x.dev\",\n  city: \"Kolkata\"\n}",
			"fontSize": 15,
			"fontFamily": 3,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "b0000089",
			"originalText": "user 42\n{\n  name: \"Souvik\",\n  email: \"s@x.dev\",\n  city: \"Kolkata\"\n}",
			"autoResize": true,
			"lineHeight": 1.2,
			"rawText": "user 42\n{\n  name: \"Souvik\",\n  email: \"s@x.dev\",\n  city: \"Kolkata\"\n}"
		},
		{
			"id": "nGqi7w4e",
			"type": "text",
			"x": 384.6875,
			"y": 14,
			"width": 140.625,
			"height": 36,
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
			"seed": 317203692,
			"version": 3,
			"versionNonce": 1301762516,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065538953,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "PATCH /users/42\n{ city: \"Pune\" }",
			"fontSize": 15,
			"fontFamily": 3,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b000008b",
			"originalText": "PATCH /users/42\n{ city: \"Pune\" }",
			"autoResize": true,
			"lineHeight": 1.2,
			"rawText": "PATCH /users/42\n{ city: \"Pune\" }"
		},
		{
			"id": "4pxskC1I",
			"type": "text",
			"x": 384.6875,
			"y": 214,
			"width": 140.625,
			"height": 36,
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
			"seed": 1391241068,
			"version": 3,
			"versionNonce": 2006869356,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065538953,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "PUT /users/42\n{ city: \"Pune\" }",
			"fontSize": 15,
			"fontFamily": 3,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b000008c",
			"originalText": "PUT /users/42\n{ city: \"Pune\" }",
			"autoResize": true,
			"lineHeight": 1.2,
			"rawText": "PUT /users/42\n{ city: \"Pune\" }"
		},
		{
			"id": "TtNZPHaQ",
			"type": "text",
			"x": 665,
			"y": 0,
			"width": 166.9921875,
			"height": 90,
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
			"seed": 1350206444,
			"version": 3,
			"versionNonce": 603322196,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065538953,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "{\n  name: \"Souvik\",\n  email: \"s@x.dev\",\n  city: \"Pune\"\n}",
			"fontSize": 15,
			"fontFamily": 3,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "b000008f",
			"originalText": "{\n  name: \"Souvik\",\n  email: \"s@x.dev\",\n  city: \"Pune\"\n}",
			"autoResize": true,
			"lineHeight": 1.2,
			"rawText": "{\n  name: \"Souvik\",\n  email: \"s@x.dev\",\n  city: \"Pune\"\n}"
		},
		{
			"id": "0Jt7Qg84",
			"type": "text",
			"x": 665,
			"y": 203,
			"width": 123.046875,
			"height": 54,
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
			"seed": 215688812,
			"version": 3,
			"versionNonce": 939972588,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065538953,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "{\n  city: \"Pune\"\n}",
			"fontSize": 15,
			"fontFamily": 3,
			"textAlign": "left",
			"verticalAlign": "middle",
			"containerId": "b0000090",
			"originalText": "{\n  city: \"Pune\"\n}",
			"autoResize": true,
			"lineHeight": 1.2,
			"rawText": "{\n  city: \"Pune\"\n}"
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