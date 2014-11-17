[StringNotEmptyTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringNotEmptyTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringNotEmptyFailNoMessage() {
		String referenceA = "foo";
		try
		{
			if(checker.isStringNotEmpty(this, referenceA))
			{
				failer.failStringNotEmpty(this, "referenceA");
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
	public void testStringNotEmptyFailMessage() {
		String referenceA = "foo";
		try
		{
			if(checker.isStringNotEmpty(this, referenceA))
			{
				failer.failStringNotEmpty(this, "referenceA", "Extra info goes here");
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
			if(checker.isStringNotEmpty(this, referenceA))
			{
				failer.failStringNotEmpty(this, "referenceA");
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
	public void testStringEmptyNoFail() {
		String referenceA = "";
		if(checker.isStringNotEmpty(this, referenceA))
		{
			failer.failStringNotEmpty(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringNotEmptyTest.testStringNotEmptyFailMessage: String 'referenceA'(foo) is NOT empty(). Extra info goes here.*

*StringNotEmptyTest.testStringNullFail: String 'referenceA'(null) is NOT empty().*

*StringNotEmptyTest.testStringNotEmptyFailNoMessage: String 'referenceA'(foo) is NOT empty().*
