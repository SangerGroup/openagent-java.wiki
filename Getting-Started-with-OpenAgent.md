First, you need to [[add OpenAgent to your build path|Adding the OpenAgent JAR to your build path in Eclipse]].
After you've added OpenAgent to your project, do this:

1. In your main file, add `implements AgentApplication` to your class definition. Your class line should look like this: `public class <project name> implements AgentApplication {`
2. Override the OpenAgent methods with these signatures: `public void configure(JFrame, FXAgent)`, and `public void show(JFrame, FXAgent)`. An empty OpenAgent application looks like this:

```java
import javax.swing.JFrame;

import openagent.api.javafx.*;
import openagent.api.Characters;

public class Testing implements AgentApplication {
	
	public static void main(String[] args) {
		OpenAgent.launchApplication(Characters.PEEDY, Testing.class);
	}

	@Override
	public void configure(JFrame arg0, FXAgent arg1) {
		
	}

	@Override
	public void show(JFrame arg0, FXAgent arg1) {
		
	}

}
```
3. [[Read the FXAgent documentation|The methods of openagent.api.javafx.FXAgent]].
4. Having trouble? [[Check out the Common Problems page|Common Problems]].