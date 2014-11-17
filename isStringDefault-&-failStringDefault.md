[StringDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/strings/StringDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testStringDefaultFailNoMessage() {
		String referenceA = "";
		try
		{
			if(checker.isStringDefault(this, referenceA))
			{
				failer.failStringDefault(this, "referenceA");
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
	public void testStringDefaultFailMessage() {
		String referenceA = "";
		try
		{
			if(checker.isStringDefault(this, referenceA))
			{
				failer.failStringDefault(this, "referenceA", "Extra info goes here");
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
		if(checker.isStringDefault(this, referenceA))
		{
			failer.failStringDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testStringNotDefaultNoFail() {
		String referenceA = "foo";
		if(checker.isStringDefault(this, referenceA))
		{
			failer.failStringDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testStringChangedDefaultFail() {
		String referenceA = "foo";
		checker.setStringDefault(referenceA);
		try
		{
			if(checker.isStringDefault(this, referenceA))
			{
				failer.failStringDefault(this, "referenceA");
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

*StringDefaultTest.testStringChangedDefaultFail: String 'referenceA'(foo) is default(foo).*

*StringDefaultTest.testStringDefaultFailNoMessage: String 'referenceA'() is default().*

*StringDefaultTest.testStringDefaultFailMessage: String 'referenceA'() is default(). Extra info goes here.*
