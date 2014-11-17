[StringNullOrEmptyTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringNullOrEmptyTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringNullOrEmptyFailNoMessage() {
		String referenceA = null;
		try
		{
			if(checker.isStringNullOrEmpty(this, referenceA))
			{
				failer.failStringNullOrEmpty(this, "referenceA");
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
	public void testStringNullOrEmptyFailMessage() {
		String referenceA = "";
		try
		{
			if(checker.isStringNullOrEmpty(this, referenceA))
			{
				failer.failStringNullOrEmpty(this, "referenceA", "Extra info goes here");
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
	public void testStringNullFail() {
		String referenceA = null;
		try
		{
			if(checker.isStringNullOrEmpty(this, referenceA))
			{
				failer.failStringNullOrEmpty(this, "referenceA");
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
	public void testStringNotEmptyNoFail() {
		String referenceA = "foo";
		if(checker.isStringNullOrEmpty(this, referenceA))
		{
			failer.failStringNullOrEmpty(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringNullOrEmptyTest.testStringNullFail: String 'referenceA'(null) is null or empty().*

*StringNullOrEmptyTest.testStringNullOrEmptyFailNoMessage: String 'referenceA'(null) is null or empty().*

*StringNullOrEmptyTest.testStringNullOrEmptyFailMessage: String 'referenceA'() is null or empty(). Extra info goes here.*
