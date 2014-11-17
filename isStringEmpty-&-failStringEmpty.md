[StringEmptyTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringEmptyTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringEmptyFailNoMessage() {
		String referenceA = "";
		try
		{
			if(checker.isStringEmpty(this, referenceA))
			{
				failer.failStringEmpty(this, "referenceA");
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
	public void testStringEmptyFailMessage() {
		String referenceA = "";
		try
		{
			if(checker.isStringEmpty(this, referenceA))
			{
				failer.failStringEmpty(this, "referenceA", "Extra info goes here");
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
	public void testStringNullNoFail() {
		String referenceA = null;
		if(checker.isStringEmpty(this, referenceA))
		{
			failer.failStringEmpty(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNotEmptyNoFail() {
		String referenceA = "foo";
		if(checker.isStringEmpty(this, referenceA))
		{
			failer.failStringEmpty(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*StringEmptyTest.testStringEmptyFailMessage: String 'referenceA'() is empty(). Extra info goes here.*

*StringEmptyTest.testStringEmptyFailNoMessage: String 'referenceA'() is empty().*

