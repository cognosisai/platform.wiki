[@cognosis/platform](README.md) / Exports

# @cognosis/platform

## Table of contents

### Interfaces

- [Frame](interfaces/Frame.md)
- [FrameInput](interfaces/FrameInput.md)
- [QandA](interfaces/QandA.md)

### Type Aliases

- [llm\_models](modules.md#llm_models)
- [nlpcloud\_models](modules.md#nlpcloud_models)
- [openai\_models](modules.md#openai_models)

### Variables

- [getOutputBuffer](modules.md#getoutputbuffer)
- [userInputSignal](modules.md#userinputsignal)
- [userOutputListenerSignal](modules.md#useroutputlistenersignal)
- [userOutputSignal](modules.md#useroutputsignal)

### Functions

- [Chatbot](modules.md#chatbot)
- [ChatbotChuck](modules.md#chatbotchuck)
- [ChatbotNilp](modules.md#chatbotnilp)
- [DumpAndRestoreCogsetTeachings](modules.md#dumpandrestorecogsetteachings)
- [IJavascript](modules.md#ijavascript)
- [IndexCog](modules.md#indexcog)
- [NLPonDB](modules.md#nlpondb)
- [TranscriptToStructuredData](modules.md#transcripttostructureddata)
- [embeddings](modules.md#embeddings)
- [embeddingsFromTextSearch](modules.md#embeddingsfromtextsearch)
- [esMappings](modules.md#esmappings)
- [keywordsFromQuery](modules.md#keywordsfromquery)
- [logger](modules.md#logger)
- [mapPromptTemplate](modules.md#mapprompttemplate)
- [mapreduce\_question\_text](modules.md#mapreduce_question_text)
- [mapreduce\_summary](modules.md#mapreduce_summary)
- [minGenerate](modules.md#mingenerate)
- [mysqlQuery](modules.md#mysqlquery)
- [nlpcloud\_generate](modules.md#nlpcloud_generate)
- [openai\_generate](modules.md#openai_generate)
- [post\_message\_filtering](modules.md#post_message_filtering)
- [promptReducer](modules.md#promptreducer)
- [promptTemplate](modules.md#prompttemplate)
- [questionAndAnswer](modules.md#questionandanswer)
- [read](modules.md#read)
- [reducePromptTemplate](modules.md#reduceprompttemplate)
- [send](modules.md#send)
- [sendread](modules.md#sendread)
- [splitPromptTemplateByLinesOfTokens](modules.md#splitprompttemplatebylinesoftokens)
- [splitPromptTemplateByTokens](modules.md#splitprompttemplatebytokens)
- [stable\_diffusion](modules.md#stable_diffusion)
- [storeEmbeddings](modules.md#storeembeddings)
- [testSession](modules.md#testsession)
- [translateQuerySpaceToAnswerSpace](modules.md#translatequeryspacetoanswerspace)
- [wf\_esindex](modules.md#wf_esindex)
- [wf\_essearch](modules.md#wf_essearch)
- [xNLPonDB](modules.md#xnlpondb)

## Type Aliases

### llm\_models

Ƭ **llm\_models**: [`openai_models`](modules.md#openai_models) \| [`nlpcloud_models`](modules.md#nlpcloud_models)

#### Defined in

[workflows/llm.ts:14](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/llm.ts#L14)

___

### nlpcloud\_models

Ƭ **nlpcloud\_models**: ``"gpt-neox-20b"``

#### Defined in

[workflows/llm.ts:13](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/llm.ts#L13)

___

### openai\_models

Ƭ **openai\_models**: ``"gpt-3"`` \| ``"text-curie-001"``

#### Defined in

[workflows/llm.ts:12](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/llm.ts#L12)

## Variables

### getOutputBuffer

• `Const` **getOutputBuffer**: `QueryDefinition`<`string`, []\>

#### Defined in

[workflows/session.ts:5](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/session.ts#L5)

___

### userInputSignal

• `Const` **userInputSignal**: `SignalDefinition`<[`UserInput`]\>

#### Defined in

[workflows/session.ts:14](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/session.ts#L14)

___

### userOutputListenerSignal

• `Const` **userOutputListenerSignal**: `SignalDefinition`<[{ `listener_wf`: `string` ; `target_wf`: `string`  }]\>

#### Defined in

[workflows/session.ts:16](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/session.ts#L16)

___

### userOutputSignal

• `Const` **userOutputSignal**: `SignalDefinition`<[`UserOutput`]\>

#### Defined in

[workflows/session.ts:15](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/session.ts#L15)

## Functions

### Chatbot

▸ **Chatbot**(`personality`, `context_length`, `user`, `message`, `session?`, `runCogs?`): `Promise`<`string`\>

**`Function`**

Invocation of chatbot function to generate a response to a message

**`Example`**

 Example of a chatbot invocation 
```ts
const response = await Chatbot( {name: "Gandalf", personaltity: "Wizard. Good, but unpredictable. Extremely powerful and wise."}, 50, 'user555555', 'Hello, there!' );
```

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `personality` | `Personality` | `undefined` | - |
| `context_length` | `number` | `undefined` | Number of previous messages to use as context |
| `user` | `string` | `undefined` | User to respond to |
| `message` | `string` | `undefined` | Message to respond to |
| `session` | `ChatSession` | `undefined` | Chat session to use (default: new session) |
| `runCogs` | `boolean` | `true` | Whether to run cogs (default: true) |

#### Returns

`Promise`<`string`\>

#### Defined in

[workflows/chatbot.ts:72](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/chatbot.ts#L72)

___

### ChatbotChuck

▸ **ChatbotChuck**(`user`, `message`): `Promise`<`string`\>

Invocation of Chatbot with the personality Chuck

**`Example`**

```ts
chatbot('anon55', 'Hello, how are you?')
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `user` | `string` | The user |
| `message` | `string` | The message |

#### Returns

`Promise`<`string`\>

The response

#### Defined in

[workflows/chatbot.ts:276](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/chatbot.ts#L276)

___

### ChatbotNilp

▸ **ChatbotNilp**(`user`, `message`): `Promise`<`string`\>

Invocation of Chatbot with the personality Nilp

**`Example`**

```ts
chatbot('anon55', 'Hello, how are you?')
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `user` | `string` | The user |
| `message` | `string` | The message |

#### Returns

`Promise`<`string`\>

The response

#### Defined in

[workflows/chatbot.ts:290](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/chatbot.ts#L290)

___

### DumpAndRestoreCogsetTeachings

▸ **DumpAndRestoreCogsetTeachings**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[workflows/chatbot.ts:416](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/chatbot.ts#L416)

___

### IJavascript

▸ **IJavascript**(`query`): `Promise`<`string`\>

GPT-3 can use a IPython/Jupyter notebook "memetic proxy" to follow instructions while writing code to solve a problem. This is a workflow that uses the memetic proxy to solve a problem, as described passed as a string.

**`Example`**

```ts
const result = await executeJavascriptNotebook('The number of legs a spider has multiplied by the estimated population in France');
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `query` | `string` | Instructions to follow which GPT-3 will try to use a Javascript Notebook to compose a solution |

#### Returns

`Promise`<`string`\>

#### Defined in

[workflows/application/ijavascript.ts:15](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/application/ijavascript.ts#L15)

___

### IndexCog

▸ **IndexCog**(`cog`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `cog` | `Cog` |

#### Returns

`Promise`<`void`\>

#### Defined in

[workflows/chatbot.ts:394](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/chatbot.ts#L394)

___

### NLPonDB

▸ **NLPonDB**(`query`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `query` | `string` |

#### Returns

`Promise`<`any`\>

#### Defined in

[workflows/mysql.ts:118](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/mysql.ts#L118)

___

### TranscriptToStructuredData

▸ **TranscriptToStructuredData**(`transcript`): `Promise`<`string`\>

Takes a transcription of a call and returns information about the call in JSON

**`Example`**

```ts
const callInfo = JSON.stringify( await getCallInfo('Caller: Hello, there!') );
```

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `transcript` | `string` | Call transcription from call |

#### Returns

`Promise`<`string`\>

JSON string with information about the call

#### Defined in

[workflows/application/call-transcription.ts:10](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/application/call-transcription.ts#L10)

___

### embeddings

▸ **embeddings**(`sentences`): `Promise`<[`string`, `number`[]][]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `sentences` | `string`[] |

#### Returns

`Promise`<[`string`, `number`[]][]\>

#### Defined in

[workflows/embeddings.ts:22](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/embeddings.ts#L22)

___

### embeddingsFromTextSearch

▸ **embeddingsFromTextSearch**(`index`, `text`, `k`): `Promise`<`any`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `string` |
| `text` | `string` |
| `k` | `number` |

#### Returns

`Promise`<`any`[]\>

#### Defined in

[workflows/embeddings.ts:61](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/embeddings.ts#L61)

___

### esMappings

▸ **esMappings**(`index`, `doc`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `string` |
| `doc` | `any` |

#### Returns

`Promise`<`void`\>

#### Defined in

[workflows/elastic.ts:32](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/elastic.ts#L32)

___

### keywordsFromQuery

▸ **keywordsFromQuery**(`query`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `query` | `string` |

#### Returns

`Promise`<`string`\>

#### Defined in

[workflows/prompt.ts:197](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/prompt.ts#L197)

___

### logger

▸ **logger**(`msg`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `msg` | `string` |

#### Returns

`Promise`<`void`\>

#### Defined in

[workflows/util.ts:12](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/util.ts#L12)

___

### mapPromptTemplate

▸ **mapPromptTemplate**(`text`, `primarySummarizeTemplate?`): `Promise`<`string`[]\>

mapPromptTemplate

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `text` | `string` | `undefined` | Input text to be processed |
| `primarySummarizeTemplate` | `string` | `'Analyze the following text for a detailed summary.\n\n{{{chunk}}}\n\nProvide a detailed summary:'` | Prompt template run on each chunk of text |

#### Returns

`Promise`<`string`[]\>

List of completions from running prompt primarySummarizeTemplate on each chunk of text

#### Defined in

[workflows/prompt.ts:346](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/prompt.ts#L346)

___

### mapreduce\_question\_text

▸ **mapreduce_question_text**(`text`, `question`, `primarySummarizeTemplate?`, `reduceSummarizeTemplate?`): `Promise`<`string`\>

mapreduce_question_text

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `text` | `string` | Text to be processed |
| `question` | `string` | - |
| `primarySummarizeTemplate` | `string` | - |
| `reduceSummarizeTemplate` | `string` | - |

#### Returns

`Promise`<`string`\>

A promise that resolves to the final answer

#### Defined in

[workflows/prompt.ts:325](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/prompt.ts#L325)

___

### mapreduce\_summary

▸ **mapreduce_summary**(`text`, `primarySummarizeTemplate?`, `reduceSummarizeTemplate?`): `Promise`<`string`\>

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `text` | `string` | `undefined` | Text to summarize which is potentially larger than the context-size of the LLM model |
| `primarySummarizeTemplate` | `string` | `'Analyze the following text for a detailed summary.\n\n{{{chunk}}}\n\nProvide a detailed summary:'` | Template to use for the map step summary |
| `reduceSummarizeTemplate` | `string` | `'These are a series of summaries that you are going to summarize:\n\n{{{chunk}}}\n\nProvide a detailed summary in the 3rd party passive voice, removing duplicate information:'` | Teomplate to use for the reduce step summary |

#### Returns

`Promise`<`string`\>

A summary of the text

#### Defined in

[workflows/prompt.ts:307](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/prompt.ts#L307)

___

### minGenerate

▸ **minGenerate**(`prompt`, `minLength`, `maxLength`, `temperature`, `endSequence?`, `model?`): `Promise`<`string`\>

**`Function`**

minGenerate

**`Description`**

A workflow that will generate text using sensible defaults to a sensible default LLM

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `prompt` | `string` | `undefined` |
| `minLength` | `number` | `undefined` |
| `maxLength` | `number` | `undefined` |
| `temperature` | `number` | `undefined` |
| `endSequence` | ``null`` \| `string` | `null` |
| `model` | [`llm_models`](modules.md#llm_models) | `'gpt-3'` |

#### Returns

`Promise`<`string`\>

#### Defined in

[workflows/llm.ts:119](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/llm.ts#L119)

___

### mysqlQuery

▸ **mysqlQuery**<`T`\>(`dbhost`, `dbuser`, `dbpassword`, `dbname`, `sql`, `parameters`): `Promise`<`T`[]\>

**`Function`**

mysqlQuery

**`Description`**

A workflow that simply calls an activity

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `dbhost` | `string` |
| `dbuser` | `string` |
| `dbpassword` | `string` |
| `dbname` | `string` |
| `sql` | `string` |
| `parameters` | `any`[] |

#### Returns

`Promise`<`T`[]\>

#### Defined in

[workflows/mysql.ts:27](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/mysql.ts#L27)

___

### nlpcloud\_generate

▸ **nlpcloud_generate**(`prompt`, `minLength?`, `maxLength?`, `lengthNoInput?`, `endSequence?`, `removeInput?`, `doSample`, `numBeams`, `earlyStopping`, `noRepeatNgramSize`, `numReturnSequences`, `topK`, `topP`, `temperature`, `repetitionPenalty`, `lengthPenalty`, `badWords`, `removeEndSequence`): `Promise`<`string`\>

**`Function`**

nlpcloud_generate

**`Description`**

A workflow that will generate text using the NLP Cloud API

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `prompt` | `string` | `undefined` |
| `minLength` | `number` | `10` |
| `maxLength` | `number` | `20` |
| `lengthNoInput` | ``null`` \| `boolean` | `null` |
| `endSequence` | ``null`` \| `string` | `null` |
| `removeInput` | `boolean` | `true` |
| `doSample` | ``null`` \| `boolean` | `undefined` |
| `numBeams` | ``null`` \| `number` | `undefined` |
| `earlyStopping` | ``null`` \| `boolean` | `undefined` |
| `noRepeatNgramSize` | ``null`` \| `number` | `undefined` |
| `numReturnSequences` | ``null`` \| `number` | `undefined` |
| `topK` | ``null`` \| `number` | `undefined` |
| `topP` | ``null`` \| `number` | `undefined` |
| `temperature` | ``null`` \| `number` | `undefined` |
| `repetitionPenalty` | ``null`` \| `number` | `undefined` |
| `lengthPenalty` | ``null`` \| `number` | `undefined` |
| `badWords` | ``null`` \| `boolean` | `undefined` |
| `removeEndSequence` | ``null`` \| `boolean` | `undefined` |

#### Returns

`Promise`<`string`\>

#### Defined in

[workflows/llm.ts:38](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/llm.ts#L38)

___

### openai\_generate

▸ **openai_generate**(`prompt`, `min_length`, `max_length`, `temperature`, `top_p`): `Promise`<`string`\>

**`Function`**

openai_generate

**`Description`**

A workflow that will generate text using the OpenAI API

#### Parameters

| Name | Type |
| :------ | :------ |
| `prompt` | `string` |
| `min_length` | `number` |
| `max_length` | `number` |
| `temperature` | `number` |
| `top_p` | `number` |

#### Returns

`Promise`<`string`\>

#### Defined in

[workflows/llm.ts:93](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/llm.ts#L93)

___

### post\_message\_filtering

▸ **post_message_filtering**(`session`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `session` | `ChatSession` |

#### Returns

`Promise`<`string`\>

#### Defined in

[workflows/chatbot.ts:421](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/chatbot.ts#L421)

___

### promptReducer

▸ **promptReducer**(`inPrompt`, `variables`, `preamble`, `instructions`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `inPrompt` | `string` |
| `variables` | `any` |
| `preamble` | `string` |
| `instructions` | `string` |

#### Returns

`Promise`<`string`\>

#### Defined in

[workflows/prompt.ts:160](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/prompt.ts#L160)

___

### promptTemplate

▸ **promptTemplate**<`T`\>(`template`, `variables`, `minLength?`, `maxLength?`, `temperature?`, `model?`): `Promise`<`string`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `template` | `string` | `undefined` |
| `variables` | `T` | `undefined` |
| `minLength` | `number` | `1` |
| `maxLength` | `number` | `50` |
| `temperature` | `number` | `0.0` |
| `model` | ``"gpt-3"`` \| ``"gpt-neox-20b"`` | `'gpt-neox-20b'` |

#### Returns

`Promise`<`string`\>

#### Defined in

[workflows/prompt.ts:15](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/prompt.ts#L15)

___

### questionAndAnswer

▸ **questionAndAnswer**(`index`, `query`): `Promise`<[`QandA`](interfaces/QandA.md)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `string` |
| `query` | `string` |

#### Returns

`Promise`<[`QandA`](interfaces/QandA.md)\>

#### Defined in

[workflows/prompt.ts:216](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/prompt.ts#L216)

___

### read

▸ **read**(`wfid`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `wfid` | `string` |

#### Returns

`Promise`<`string`\>

#### Defined in

[workflows/session.ts:181](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/session.ts#L181)

___

### reducePromptTemplate

▸ **reducePromptTemplate**(`completions`, `reduceTemplate?`): `Promise`<`string`\>

reducePromptTemplate

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `completions` | `string`[] | `undefined` | Array of completions, usually output from mapPromptTemplate |
| `reduceTemplate` | `string` | `'These are a series of summaries that you are going to summarize:\n\n{{{chunk}}}\n\nProvide a detailed summary, but removing duplicate information:'` | Prompt template run on completions to reduce them to a single summary |

#### Returns

`Promise`<`string`\>

Final return value of the reduce prompt templates being run on completions from the map prompt templates.

#### Defined in

[workflows/prompt.ts:371](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/prompt.ts#L371)

___

### send

▸ **send**(`wfid`, `message`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `wfid` | `string` |
| `message` | [`FrameInput`](interfaces/FrameInput.md) |

#### Returns

`Promise`<`void`\>

#### Defined in

[workflows/session.ts:175](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/session.ts#L175)

___

### sendread

▸ **sendread**(`wfid`, `message`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `wfid` | `string` |
| `message` | [`Frame`](interfaces/Frame.md) |

#### Returns

`Promise`<`string`\>

#### Defined in

[workflows/session.ts:198](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/session.ts#L198)

___

### splitPromptTemplateByLinesOfTokens

▸ **splitPromptTemplateByLinesOfTokens**(`data`, `template`, `minLength?`, `maxLength?`, `temperature?`): `Promise`<[`string`, `string`, `number`[]][]\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `data` | `string` | `undefined` |
| `template` | `string` | `undefined` |
| `minLength` | `number` | `1` |
| `maxLength` | `number` | `50` |
| `temperature` | `number` | `0.0` |

#### Returns

`Promise`<[`string`, `string`, `number`[]][]\>

#### Defined in

[workflows/prompt.ts:83](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/prompt.ts#L83)

___

### splitPromptTemplateByTokens

▸ **splitPromptTemplateByTokens**(`data`, `template`, `minLength?`, `maxLength?`, `temperature?`): `Promise`<[`string`, `string`][]\>

**`Function`**

splitPromptTemplateByTokens

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `data` | `string` | `undefined` |
| `template` | `string` | `undefined` |
| `minLength` | `number` | `1` |
| `maxLength` | `number` | `50` |
| `temperature` | `number` | `0.0` |

#### Returns

`Promise`<[`string`, `string`][]\>

#### Defined in

[workflows/prompt.ts:47](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/prompt.ts#L47)

___

### stable\_diffusion

▸ **stable_diffusion**(`prompt`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `prompt` | `string` |

#### Returns

`Promise`<`string`\>

#### Defined in

[workflows/util.ts:8](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/util.ts#L8)

___

### storeEmbeddings

▸ **storeEmbeddings**(`sentences`, `index`, `documents`, `alsoTokenize?`): `Promise`<`string`\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `sentences` | `string`[] | `undefined` |
| `index` | `string` | `undefined` |
| `documents` | `any`[] | `undefined` |
| `alsoTokenize` | `boolean` | `false` |

#### Returns

`Promise`<`string`\>

#### Defined in

[workflows/embeddings.ts:28](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/embeddings.ts#L28)

___

### testSession

▸ **testSession**(`first_message`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `first_message` | [`Frame`](interfaces/Frame.md) |

#### Returns

`Promise`<`void`\>

#### Defined in

[workflows/session.ts:217](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/session.ts#L217)

___

### translateQuerySpaceToAnswerSpace

▸ **translateQuerySpaceToAnswerSpace**(`query`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `query` | `string` |

#### Returns

`Promise`<`string`\>

#### Defined in

[workflows/prompt.ts:179](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/prompt.ts#L179)

___

### wf\_esindex

▸ **wf_esindex**(`pindex`, `pdocument`): `Promise`<`void`\>

**`Function`**

wf_esindex

**`Description`**

A workflow that will index a document into Elasticsearch

#### Parameters

| Name | Type |
| :------ | :------ |
| `pindex` | `string` |
| `pdocument` | `any` |

#### Returns

`Promise`<`void`\>

#### Defined in

[workflows/elastic.ts:14](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/elastic.ts#L14)

___

### wf\_essearch

▸ **wf_essearch**(`index`, `query`): `Promise`<`any`\>

**`Function`**

wf_essearch

**`Description`**

A workflow that will search Elasticsearch

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `string` |
| `query` | `any` |

#### Returns

`Promise`<`any`\>

#### Defined in

[workflows/elastic.ts:27](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/elastic.ts#L27)

___

### xNLPonDB

▸ **xNLPonDB**(`host`, `username`, `password`, `dbname`, `query`): `Promise`<`any`\>

**`Function`**

xNLPonDB

**`Description`**

Takes a natural language query and translates it into SQL.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `host` | `string` | - |
| `username` | `string` | - |
| `password` | `string` | - |
| `dbname` | `string` | - |
| `query` | `string` | The natural language query to parse. |

#### Returns

`Promise`<`any`\>

- The results of the SQL query.

#### Defined in

[workflows/mysql.ts:44](https://github.com/cognosisai/platform/blob/08d2398/src/workflows/mysql.ts#L44)
