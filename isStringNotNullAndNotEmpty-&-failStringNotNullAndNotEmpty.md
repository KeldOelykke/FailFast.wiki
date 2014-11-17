[StringNotNullAndNotEmptyTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringNotNullAndNotEmptyTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringNotNullAndNotEmptyFailNoMessage() {
		String referenceA = "foo";
		try
		{
			if(checker.isStringNotNullAndNotEmpty(this, referenceA))
			{
				failer.failStringNotNullAndNotEmpty(this, "referenceA");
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
	public void testStringNotNullAndNotEmptyFailMessage() {
		String referenceA = "bar";
		try
		{
			if(checker.isStringNotNullAndNotEmpty(this, referenceA))
			{
				failer.failStringNotNullAndNotEmpty(this, "referenceA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	public void testStringNullFail() {
		String referenceA = null;
		if(checker.isStringNotNullAndNotEmpty(this, referenceA))
		{
			failer.failStringNotNullAndNotEmpty(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	@Test
	public void testStringEmptyNoFail() {
		String referenceA = "";
		if(checker.isStringNotNullAndNotEmpty(this, referenceA))
		{
			failer.failStringNotNullAndNotEmpty(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringNotNullAndNotEmptyTest.testStringNotNullAndNotEmptyFailNoMessage: String 'referenceA'(foo) is NOT null and NOT empty().*

*StringNotNullAndNotEmptyTest.testStringNotNullAndNotEmptyFailMessage: String 'referenceA'(bar) is NOT null and NOT empty(). Extra info goes here.*

	