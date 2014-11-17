[StringNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringNullFailNoMessage() {
		String referenceNull = null;
		try
		{
			if(checker.isStringNull(this, referenceNull))
			{
				failer.failStringNull(this, "referenceNull");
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
	public void testStringNullFailMessage() {
		String referenceNull = null;
		try
		{
			if(checker.isStringNull(this, referenceNull))
			{
				failer.failStringNull(this, "referenceNull", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testStringNotNullNoFail() {
		String referenceNotNull = "notnull";
		if(checker.isStringNull(this, referenceNotNull))
		{
			failer.failStringNull(this, "referenceNotNull");
		}
		assertTrue("Expected referenceNotNull to pass the null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringNullTest.testStringNullFailMessage: String 'referenceNull'(null) is null. Extra info goes here.*

*StringNullTest.testStringNullFailNoMessage: String 'referenceNull'(null) is null.*

