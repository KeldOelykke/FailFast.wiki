At each call the default exception and message can be customized using the call contract created by an asserting checker-call.


[ExceptionMessages2CustomizeTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/Examples/src/starkcoder/failfast/examples/exceptionmessages2customize/ExceptionMessages2CustomizeTest.java)

	// Contract Customization
	
	@Test(expected=NullPointerException.class)
	public void testObjectNullContractCustomNullPointerExceptionNoMessage() {
		Object referenceNull = null;
		try
		{
			if(checker.isObjectNull(this, referenceNull))
			{
				contractor.getContractWithCaller(this).setCustomFailExceptionType(NullPointerException.class);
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
	
	@Test(expected=NullPointerException.class)
	public void testObjectNullContractCustomNullPointerExceptionMessage() {
		Object referenceNull = null;
		try
		{
			if(checker.isObjectNull(this, referenceNull))
			{
				contractor.getContractWithCaller(this).setCustomFailExceptionType(NullPointerException.class);
				contractor.getContractWithCaller(this).setCustomFailMessagePostfix("Extra info goes here.");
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
	public void testObjectNullContractCustomFailMessageFormat() {
		Object referenceNull = null;
		try
		{
			if(checker.isObjectNull(this, referenceNull))
			{
				contractor.getContractWithCaller(this).setCustomFailMessageFormat("%s: I am so tired of Object '%s' being null.");
				failer.failObjectNull(this, "referenceNull");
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
	public void testObjectNullContractCustomFailMessageFormatAndArguments() {
		Object referenceNull = null;
		try
		{
			if(checker.isObjectNull(this, referenceNull))
			{
				contractor.getContractWithCaller(this).setCustomFailMessageFormat("Object '%s' is null - reported by Caller '%s'.");
				contractor.getContractWithCaller(this).setCustomFailMessageArguments("fu1, fu0");
				failer.failObjectNull(this, "referenceNull");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}

***

*ExceptionMessages2CustomizeTest.testObjectNullContractCustomNullPointerExceptionNoMessage: Object 'referenceNull' is null.*

*ExceptionMessages2CustomizeTest.testObjectNullContractCustomNullPointerExceptionMessage: Object 'referenceNull' is null.Extra info goes here.*

*ExceptionMessages2CustomizeTest.testObjectNullContractCustomFailMessageFormat: I am so tired of Object 'referenceNull' being null.*

*Object 'referenceNull' is null - reported by Caller 'ExceptionMessages2CustomizeTest.testObjectNullContractCustomFailMessageFormatAndArguments'.*


