[StringNotNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringNotNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringNotNullFailNoMessage() {
		String referenceNotNull = "notnull";
		try
		{
			if(checker.isStringNotNull(this, referenceNotNull))
			{
				failer.failStringNotNull(this, "referenceNotNull");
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
	public void testStringNotNullFailMessage() {
		String referenceNotNull = "notnullatall";
		try
		{
			if(checker.isStringNotNull(this, referenceNotNull))
			{
				failer.failStringNotNull(this, "referenceNotNull", "Extra info goes here");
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
	public void testObjectNullNoFail() {
		String referenceNull = null;
		if(checker.isStringNotNull(this, referenceNull))
		{
			failer.failStringNotNull(this, "referenceNull");
		}
		assertTrue("Expected referenceNull to pass the not-null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringNotNullTest.testStringNotNullFailNoMessage: String 'referenceNotNull'(notnull) is null.*

*StringNotNullTest.testStringNotNullFailMessage: String 'referenceNotNull'(notnullatall) is NOT null. Extra info goes here.*
