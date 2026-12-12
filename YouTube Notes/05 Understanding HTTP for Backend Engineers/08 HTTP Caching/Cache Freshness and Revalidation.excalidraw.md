---

excalidraw-plugin: parsed
tags: [excalidraw]

---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'


# Excalidraw Data

## Text Elements
HTTP caching: freshness, then revalidation ^t000001d

either way the copy is
fresh again for 10 s ^t0000029

ETag = fingerprint (hash)
of the response body.
Last-Modified = when the
resource last changed. ^t000002a

1) First GET
200 OK + body
Cache-Control: max-age=10
ETag: "3141"
Last-Modified: 13:48:33 ^Y3oobQmz

2) Within 10 s
copy is FRESH
serve from browser cache
(no request at all) ^vr3e9Xrw

3) After 10 s: STALE
revalidate with a
conditional GET:
If-None-Match: "3141"
If-Modified-Since: 13:48:33 ^PGzR1Iv8

resource
changed? ^bh4qlL9q

4a) No
304 Not Modified
no body sent
-> reuse the cached copy ^cgMBwUYu

4b) Yes
200 OK + new body
new ETag: "2943"
-> replace the cached copy ^BMGhy5Km

%%
## Drawing
```json
{
	"type": "excalidraw",
	"version": 2,
	"source": "https://github.com/zsviczian/obsidian-excalidraw-plugin/releases/tag/2.30.0",
	"elements": [
		{
			"id": "t000001d",
			"type": "text",
			"x": 0,
			"y": 0,
			"width": 546.5985107421875,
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
			"seed": 394987264,
			"version": 2,
			"versionNonce": 2055792384,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065673020,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "HTTP caching: freshness, then revalidation",
			"fontSize": 26,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "HTTP caching: freshness, then revalidation",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "HTTP caching: freshness, then revalidation"
		},
		{
			"id": "b000001e",
			"type": "rectangle",
			"x": 0,
			"y": 60,
			"width": 230,
			"height": 130,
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
			"seed": 1070393600,
			"version": 3,
			"versionNonce": 2065025280,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "Y3oobQmz"
				},
				{
					"id": "a0000021",
					"type": "arrow"
				}
			],
			"updated": 1797065673021,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b000001f",
			"type": "rectangle",
			"x": 280,
			"y": 60,
			"width": 210,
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
			"index": "a2",
			"roundness": {
				"type": 3
			},
			"seed": 512894720,
			"version": 4,
			"versionNonce": 1693944064,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "vr3e9Xrw"
				},
				{
					"id": "a0000021",
					"type": "arrow"
				},
				{
					"id": "a0000022",
					"type": "arrow"
				}
			],
			"updated": 1797065673022,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b0000020",
			"type": "rectangle",
			"x": 540,
			"y": 60,
			"width": 250,
			"height": 130,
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
			"index": "a3",
			"roundness": {
				"type": 3
			},
			"seed": 1749534976,
			"version": 4,
			"versionNonce": 123218176,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "PGzR1Iv8"
				},
				{
					"id": "a0000022",
					"type": "arrow"
				},
				{
					"id": "a0000024",
					"type": "arrow"
				}
			],
			"updated": 1797065673022,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "a0000021",
			"type": "arrow",
			"x": 232,
			"y": 125,
			"width": 46,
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
			"index": "a4",
			"roundness": null,
			"seed": 2008368896,
			"version": 4,
			"versionNonce": 1086801664,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065673021,
			"link": null,
			"locked": false,
			"customData": null,
			"points": [
				[
					0.5,
					0
				],
				[
					45.5,
					0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b000001e",
				"focus": 0,
				"gap": 2
			},
			"endBinding": {
				"elementId": "b000001f",
				"focus": -0.0,
				"gap": 2
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "a0000022",
			"type": "arrow",
			"x": 492,
			"y": 125,
			"width": 46,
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
			"seed": 2120657152,
			"version": 4,
			"versionNonce": 786532096,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065673022,
			"link": null,
			"locked": false,
			"customData": null,
			"points": [
				[
					0.5,
					0
				],
				[
					45.5,
					0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b000001f",
				"focus": 0,
				"gap": 2
			},
			"endBinding": {
				"elementId": "b0000020",
				"focus": -0.0,
				"gap": 2
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "b0000023",
			"type": "diamond",
			"x": 565,
			"y": 240,
			"width": 200,
			"height": 120,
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
			"index": "a6",
			"roundness": null,
			"seed": 2138334976,
			"version": 5,
			"versionNonce": 1801808128,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "bh4qlL9q"
				},
				{
					"id": "a0000024",
					"type": "arrow"
				},
				{
					"id": "a0000027",
					"type": "arrow"
				},
				{
					"id": "a0000028",
					"type": "arrow"
				}
			],
			"updated": 1797065673023,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "a0000024",
			"type": "arrow",
			"x": 665,
			"y": 192,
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
			"index": "a7",
			"roundness": null,
			"seed": 766085376,
			"version": 4,
			"versionNonce": 1482352384,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065673022,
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
				"elementId": "b0000020",
				"focus": -0.0,
				"gap": 2
			},
			"endBinding": {
				"elementId": "b0000023",
				"focus": 0,
				"gap": 2.23606797749979
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "b0000025",
			"type": "rectangle",
			"x": 820,
			"y": 240,
			"width": 250,
			"height": 120,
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
			"index": "a8",
			"roundness": {
				"type": 3
			},
			"seed": 38766336,
			"version": 3,
			"versionNonce": 1042188544,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "cgMBwUYu"
				},
				{
					"id": "a0000027",
					"type": "arrow"
				}
			],
			"updated": 1797065673023,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "b0000026",
			"type": "rectangle",
			"x": 540,
			"y": 420,
			"width": 250,
			"height": 120,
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
			"index": "a9",
			"roundness": {
				"type": 3
			},
			"seed": 831547648,
			"version": 3,
			"versionNonce": 214976768,
			"isDeleted": false,
			"boundElements": [
				{
					"type": "text",
					"id": "BMGhy5Km"
				},
				{
					"id": "a0000028",
					"type": "arrow"
				}
			],
			"updated": 1797065673023,
			"link": null,
			"locked": false,
			"customData": null
		},
		{
			"id": "a0000027",
			"type": "arrow",
			"x": 767,
			"y": 300,
			"width": 51,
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
			"index": "aA",
			"roundness": null,
			"seed": 1019651840,
			"version": 4,
			"versionNonce": 1815045888,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065673023,
			"link": null,
			"locked": false,
			"customData": null,
			"points": [
				[
					0.5,
					0
				],
				[
					50.5,
					0
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b0000023",
				"focus": 0,
				"gap": 2.23606797749979
			},
			"endBinding": {
				"elementId": "b0000025",
				"focus": -0.0,
				"gap": 2
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "a0000028",
			"type": "arrow",
			"x": 665,
			"y": 362,
			"width": 0,
			"height": 56,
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
			"seed": 1436240128,
			"version": 4,
			"versionNonce": 1992402688,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065673023,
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
					55.5
				]
			],
			"lastCommittedPoint": null,
			"startBinding": {
				"elementId": "b0000023",
				"focus": -0.0,
				"gap": 2.23606797749979
			},
			"endBinding": {
				"elementId": "b0000026",
				"focus": 0,
				"gap": 2
			},
			"startArrowhead": null,
			"endArrowhead": "arrow",
			"elbowed": false
		},
		{
			"id": "t0000029",
			"type": "text",
			"x": 820,
			"y": 375,
			"width": 162.51113891601562,
			"height": 37.5,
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
			"index": "aC",
			"roundness": null,
			"seed": 1532610304,
			"version": 2,
			"versionNonce": 510633728,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065673020,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "either way the copy is\nfresh again for 10 s",
			"fontSize": 15,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "either way the copy is\nfresh again for 10 s",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "either way the copy is\nfresh again for 10 s"
		},
		{
			"id": "t000002a",
			"type": "text",
			"x": 0,
			"y": 230,
			"width": 187.5613250732422,
			"height": 75,
			"angle": 0,
			"strokeColor": "#1971c2",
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
			"seed": 1967794432,
			"version": 2,
			"versionNonce": 2130856192,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065673020,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "ETag = fingerprint (hash)\nof the response body.\nLast-Modified = when the\nresource last changed.",
			"fontSize": 15,
			"fontFamily": 5,
			"textAlign": "left",
			"verticalAlign": "top",
			"containerId": null,
			"originalText": "ETag = fingerprint (hash)\nof the response body.\nLast-Modified = when the\nresource last changed.",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "ETag = fingerprint (hash)\nof the response body.\nLast-Modified = when the\nresource last changed."
		},
		{
			"id": "Y3oobQmz",
			"type": "text",
			"x": 24.119346618652344,
			"y": 81.25,
			"width": 181.7613067626953,
			"height": 87.5,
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
			"seed": 534955776,
			"version": 3,
			"versionNonce": 502580992,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065673023,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "1) First GET\n200 OK + body\nCache-Control: max-age=10\nETag: \"3141\"\nLast-Modified: 13:48:33",
			"fontSize": 14,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b000001e",
			"originalText": "1) First GET\n200 OK + body\nCache-Control: max-age=10\nETag: \"3141\"\nLast-Modified: 13:48:33",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "1) First GET\n200 OK + body\nCache-Control: max-age=10\nETag: \"3141\"\nLast-Modified: 13:48:33"
		},
		{
			"id": "vr3e9Xrw",
			"type": "text",
			"x": 292.2543640136719,
			"y": 87.5,
			"width": 185.49127197265625,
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
			"index": "aF",
			"roundness": null,
			"seed": 1173481216,
			"version": 3,
			"versionNonce": 2111777024,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065673023,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "2) Within 10 s\ncopy is FRESH\nserve from browser cache\n(no request at all)",
			"fontSize": 15,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b000001f",
			"originalText": "2) Within 10 s\ncopy is FRESH\nserve from browser cache\n(no request at all)",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "2) Within 10 s\ncopy is FRESH\nserve from browser cache\n(no request at all)"
		},
		{
			"id": "PGzR1Iv8",
			"type": "text",
			"x": 573.5873565673828,
			"y": 81.25,
			"width": 182.82528686523438,
			"height": 87.5,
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
			"seed": 488441600,
			"version": 3,
			"versionNonce": 834922240,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065673023,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "3) After 10 s: STALE\nrevalidate with a\nconditional GET:\nIf-None-Match: \"3141\"\nIf-Modified-Since: 13:48:33",
			"fontSize": 14,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b0000020",
			"originalText": "3) After 10 s: STALE\nrevalidate with a\nconditional GET:\nIf-None-Match: \"3141\"\nIf-Modified-Since: 13:48:33",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "3) After 10 s: STALE\nrevalidate with a\nconditional GET:\nIf-None-Match: \"3141\"\nIf-Modified-Since: 13:48:33"
		},
		{
			"id": "bh4qlL9q",
			"type": "text",
			"x": 630.3119354248047,
			"y": 280,
			"width": 69.37612915039062,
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
			"index": "aH",
			"roundness": null,
			"seed": 119056128,
			"version": 3,
			"versionNonce": 705825024,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065673023,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "resource\nchanged?",
			"fontSize": 16,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b0000023",
			"originalText": "resource\nchanged?",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "resource\nchanged?"
		},
		{
			"id": "cgMBwUYu",
			"type": "text",
			"x": 853.2068481445312,
			"y": 262.5,
			"width": 183.5863037109375,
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
			"index": "aI",
			"roundness": null,
			"seed": 2053506816,
			"version": 3,
			"versionNonce": 1051657984,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065673023,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "4a) No\n304 Not Modified\nno body sent\n-> reuse the cached copy",
			"fontSize": 15,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b0000025",
			"originalText": "4a) No\n304 Not Modified\nno body sent\n-> reuse the cached copy",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "4a) No\n304 Not Modified\nno body sent\n-> reuse the cached copy"
		},
		{
			"id": "BMGhy5Km",
			"type": "text",
			"x": 567.5743026733398,
			"y": 442.5,
			"width": 194.8513946533203,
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
			"index": "aJ",
			"roundness": null,
			"seed": 1846355712,
			"version": 3,
			"versionNonce": 216590592,
			"isDeleted": false,
			"boundElements": null,
			"updated": 1797065673023,
			"link": null,
			"locked": false,
			"customData": null,
			"text": "4b) Yes\n200 OK + new body\nnew ETag: \"2943\"\n-> replace the cached copy",
			"fontSize": 15,
			"fontFamily": 5,
			"textAlign": "center",
			"verticalAlign": "middle",
			"containerId": "b0000026",
			"originalText": "4b) Yes\n200 OK + new body\nnew ETag: \"2943\"\n-> replace the cached copy",
			"autoResize": true,
			"lineHeight": 1.25,
			"rawText": "4b) Yes\n200 OK + new body\nnew ETag: \"2943\"\n-> replace the cached copy"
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