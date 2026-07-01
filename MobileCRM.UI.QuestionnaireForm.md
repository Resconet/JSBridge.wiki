# MobileCRM.UI.QuestionnaireForm Object

[v10.3] Represents the Javascript equivalent of native questionnaire form object.

### Properties

**Property** | **Type** | Description
---|---|---
**form** | **MobileCRM.UI.Form** | Gets the form which hosts the questionnaire.
**groups** | **MobileCRM.UI.QuestionnaireForm.Group[]** | A list of <see cref="MobileCRM.UI.QuestionnaireForm.Group">QuestionnaireForm.Group</see> objects.
**questions** | **MobileCRM.UI.QuestionnaireForm.Question[]** | A list of <see cref="MobileCRM.UI.QuestionnaireForm.Question">QuestionnaireForm.Question</see> objects.
**relationship** | **MobileCRM.Relationship** | Gets the relation source and related entity. &quot;null&quot;, if there is no relationship.
### Methods

**Method** | Description
---|---
**[cancelValidation](MobileCRM.UI.QuestionnaireForm.cancelValidation)** | Stops the onSave validation and optionally causes an error message to be displayed.
**[findGroupById](MobileCRM.UI.QuestionnaireForm.findGroupById)** | Returns the question group with given id.
**[findGroupByName](MobileCRM.UI.QuestionnaireForm.findGroupByName)** | Returns the question group with given name.
**[findQuestionById](MobileCRM.UI.QuestionnaireForm.findQuestionById)** | Returns the question item with given id.
**[findQuestionByName](MobileCRM.UI.QuestionnaireForm.findQuestionByName)** | Returns the question item with given name.
**[suspendPostSave](MobileCRM.UI.QuestionnaireForm.suspendPostSave)** | Suspends current &quot;onPostSave&quot; operations and allows performing another asynchronous tasks before the form is closed.
**[suspendSave](MobileCRM.UI.QuestionnaireForm.suspendSave)** | Suspends current &quot;onSave&quot; validation and allows performing another asynchronous tasks to determine the validation result
### Functions

**Function** | Description
---|---
**[changeLookupQuestionSetup](MobileCRM.UI.QuestionnaireForm.changeLookupQuestionSetup)** | Sets the views and filters for specified lookup question.
**[deleteGroup](MobileCRM.UI.QuestionnaireForm.deleteGroup)** | Deletes an instance of repeatable group with all its questions and adjusts the repeatIndex for all instances of the same template group with higher index.
**[executeQuestionAction](MobileCRM.UI.QuestionnaireForm.executeQuestionAction)** | [v19.1] Asynchronously focuses the question and executes its operations, e.g. Scan Barcode, Run OCR, etc...
**[focusQuestion](MobileCRM.UI.QuestionnaireForm.focusQuestion)** | Asynchronously sets the focus on given question.
**[getQuestionnaireEntity](MobileCRM.UI.QuestionnaireForm.getQuestionnaireEntity)** | Requests the Questionnaire entity.
**[onAnswerChanged](MobileCRM.UI.QuestionnaireForm.onAnswerChanged)** | [v11.2] Binds or unbinds the handler for specific question change event on QuestionnaireForm.
**[onChange](MobileCRM.UI.QuestionnaireForm.onChange)** | Binds or unbinds the handler for onChange event on QuestionnaireForm.
**[onCommand](MobileCRM.UI.QuestionnaireForm.onCommand)** | Binds or unbinds the handler for QuestionnaireForm command.
**[onDeleteGroup](MobileCRM.UI.QuestionnaireForm.onDeleteGroup)** | Binds or unbinds the handler for onDeleteGroup event on QuestionnaireForm.
**[onPostSave](MobileCRM.UI.QuestionnaireForm.onPostSave)** | Binds or unbinds the handler for onPostSave event on QuestionnaireForm.
**[onRepeatGroup](MobileCRM.UI.QuestionnaireForm.onRepeatGroup)** | Binds or unbinds the handler for onRepeatGroup event on QuestionnaireForm.
**[onSave](MobileCRM.UI.QuestionnaireForm.onSave)** | Binds or unbinds the handler for onSave event on QuestionnaireForm.
**[overridePicklistOptions](MobileCRM.UI.QuestionnaireForm.overridePicklistOptions)** | Overrides the list of options for given picklist question.
**[repeatGroup](MobileCRM.UI.QuestionnaireForm.repeatGroup)** | Duplicates repeatable group with all its questions. The name of the group will contain the lowest available repeatIndex and suffix in form #00X.
**[repeatGroupAsync](MobileCRM.UI.QuestionnaireForm.repeatGroupAsync)** | Duplicates repeatable group with all its questions. The name of the group will contain the lowest available repeatIndex and suffix in form #00X.
**[requestObject](MobileCRM.UI.QuestionnaireForm.requestObject)** | Requests the managed QuestionnaireForm object.
**[trySetAnswer](MobileCRM.UI.QuestionnaireForm.trySetAnswer)** | Asynchronously sets the answer value for given question.
**[trySetImageAnswer](MobileCRM.UI.QuestionnaireForm.trySetImageAnswer)** | Asynchronously sets the answer value for given image question.
### Objects

**Objects** | Description
---|---
**[Group](MobileCRM.UI.QuestionnaireForm.Group)** | 
**[Question](MobileCRM.UI.QuestionnaireForm.Question)** | 
