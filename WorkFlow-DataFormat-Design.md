_**WorkFlow DataFormat Design**_

json 文件分为 nodes 和 edges 节点  
## nodes
* id `int`
* name `string`
* type `string` `action | question`
* metaData `json`
### nodes-metaData-json
_**type="action"**_
* outputPath `string`
* calculateParam `any`
### nodes-metaData-array
_**type="question"**_
* conditionId `int`
* conditionType `string` 
* condition `string`
* conditionValue `any`
* conditionLabel `string`

***

## edges
* source `int`
* target `int`
* type `string`
* metaData `json`

### edges-metaData-judge `array`
* conditionId `int`
* conditionRes `boolean`

[workFlow Json](https://github.com/zuston/MIP-Searching/blob/master/src/main/java/workflow/workflow.json)