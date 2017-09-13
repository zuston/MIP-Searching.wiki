_**WorkFlow DataFormat Design**_

nodes 节点存在两种类型，action 和 question 模块，action 负责计算，question 负责流程判断  

edges 节点连接两个模块之间的计算，依旧同上分为两种类型，如为 question 类型时候，则需要加入对应条件的满足情况。judge 节点下则为判断情况，njudge 则为不满足以下情况的状态（详见[workFlow Json](https://github.com/zuston/MIP-Searching/blob/master/src/main/java/workflow/workflow.json)）


**json 文件分为 nodes 和 edges 节点** 
## nodes
* id `int`
* name `string`
* type `string` `action | question`
* metaData `json`
### nodes-metaData-json
_**type="action"**_
* outputPath `Array<String>`
* inputPath `Array<String>`
* inputParam `Array<String>`
### nodes-metaData-array
_**type="question"**_
* conditionId `int`
* conditionType `string<包含简单循环和文件是否存在判断>` 
* condition `string<针对于简单循环和步长等>`
* conditionValue `any<针对于简单循环的判断条件>`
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

`example` ：[workFlow Json](https://github.com/zuston/MIP-Searching/blob/master/src/main/java/workflow/workflow.json)