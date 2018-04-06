Below example uses Java to print a simple message in the console. We shall understand the maven dependencies and project set-up in 3rd chapter. 

public class JexlDemoSystemOut {

	public static void main(String[] args) {
		
		/* create JexlEngine */
JexlEngine jexl = new JexlBuilder().create();

		JexlContext context = new MapContext();
		context.set("out", System.out);

		JexlExpression e = jexl
				.createExpression("out.println(\"Printing Message\")");
		
e.evaluate(context);

	}
}



# Output:Printing Message



JexlEngine will evaluate JexlExpression(out.println("Printing Message")) over the JexlContext. The actual Jexl expresson is provided as the parameter to the JexlExpression. JexlContext consists of Key-value pair. 

In JexlContext, we have put the value “System.out” as “out” . So, when JexlExpression evalute the expression (out.println("Printing Message")) then “out” will be replaced as “System.out” and so finally System.out.println("Printing Message") will be exexuted and so message(“Printing Message”) is printed in the console. 
