1. **A great debugging tool for your scripts**. You can run the script once and make sure that everything works as it was intended there are no errors. This saves a lot of time in comparison with debugging on workflow. Imagine that you need to automatically assign an issue to a project leader if no component manager is appointed. The console will allow you to test your script with one click, without endlessly editing and publishing workflow. 
To do this, simply define a specific task in the issue variable and start testing:

```groovy
import com.atlassian.jira.component.ComponentAccessor;
def issue = ComponentAccessor.issueManager.getIssueObject('TEST-123')
```

![](https://cloclo10.datacloudmail.ru/weblink/view/44VD/r1Z99se7x?etag=497E3B6556E58CBBD00D4FA8D79D8AC7273EE8F7&key=ff9cae99020680c8db011c5c19500ee4aad76a2c)