The default exception types and messages can be customized globally using the Failer instance.


[ExceptionMessages2CustomizeTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/Examples/src/starkcoder/failfast/examples/exceptionmessages2customize/ExceptionMessages2CustomizeTest.java)

	// Failer Customizations
	
	@Test(expected=NullPointerException.class)
	public void testObjectNullFailerCustomNullPointerExceptionNoMessage() {
		
		{ // Failer costumizations could be done at application startup
			String failerSpecificationAndMethodID = "IObjectNullFail.failObjectNull(Object caller, String referenceName)";
			this.failer.registerCustomFailExceptionType(failerSpecificationAndMethodID, NullPointerException.class);
		}
		
		Object referenceNull = null;
		try
		{
			if(checker.isObjectNull(this, referenceNull))
			{
				failer.failObjectNull(this, "referenceNull");
			}
		}
		catch(NullPointerException customException)
		{
			assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
			System.out.println(customException.getMessage());
			throw customException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectNullFailerCustomNullPointerExceptionMessage() {

		{ // Failer costumizations could be done at application startup
			String failerSpecificationAndMethodID = "IObjectNullFail.failObjectNull(Object caller, String referenceName, String message)";
			this.failer.registerCustomFailExceptionType(failerSpecificationAndMethodID, NullPointerException.class);
			this.failer.unregisterCustomFailExceptionType(failerSpecificationAndMethodID); // revert to default
		}

		Object referenceNull = null;
		try
		{
			if(checker.isObjectNull(this, referenceNull))
			{
				failer.failObjectNull(this, "referenceNull", "Extra info goes here.");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectNullFailerCustomFailMessageFormat() {

		{ // Failer costumizations could be done at application startup
			String failerSpecificationAndMethodID = "IObjectNullFail.failObjectNull(Object caller, String referenceName, String message)";
			this.failer.registerCustomFailMessageFormat(failerSpecificationAndMethodID, "%s: I am so tired of Object '%s' being null. %s");
		}

		Object referenceNull = null;
		try
		{
			if(checker.isObjectNull(this, referenceNull))
			{
				failer.failObjectNull(this, "referenceNull", "Extra info goes here.");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			String s = this.getClass().getSimpleName() + ".testObjectNullFailerCustomFailMessageFormat: I am so tired of Object 'referenceNull' being null. Extra info goes here.";
			assertEquals("Expected exception in failer", s, failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testObjectNullFailerCustomFailMessageFormatAndArguments() {
		
		{ // Failer costumizations could be done at application startup
			String failerSpecificationAndMethodID = "IObjectNullFail.failObjectNull(Object caller, String referenceName, String message)";
			this.failer.registerCustomFailMessageFormat(failerSpecificationAndMethodID, "Object '%s' is null - reported by Caller '%s'. %s");
			this.failer.registerCustomFailMessageArguments(failerSpecificationAndMethodID, "fu1, fu0, fu2"); // just swapping them
		}

		Object referenceNull = null;
		try
		{
			if(checker.isObjectNull(this, referenceNull))
			{
				failer.failObjectNull(this, "referenceNull", "Extra info goes here.");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			String s = "Object 'referenceNull' is null - reported by Caller '" + this.getClass().getSimpleName() + ".testObjectNullFailerCustomFailMessageFormatAndArguments'. Extra info goes here.";
			assertEquals("Expected exception in failer", s, failFastException.getMessage());
			throw failFastException;
		}
	}

***

*ExceptionMessages2CustomizeTest.testObjectNullFailerCustomNullPointerExceptionNoMessage: Object 'referenceNull' is null.*

*ExceptionMessages2CustomizeTest.testObjectNullFailerCustomFailMessageFormat: I am so tired of Object 'referenceNull' being null. Extra info goes here.*

*Object 'referenceNull' is null - reported by Caller 'ExceptionMessages2CustomizeTest.testObjectNullFailerCustomFailMessageFormatAndArguments'. Extra info goes here.*

*ExceptionMessages2CustomizeTest.testObjectNullFailerCustomNullPointerExceptionMessage: Object 'referenceNull' is null. Extra info goes here.*

