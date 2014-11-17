[BooleanNotDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/booleans/BooleanNotDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testBooleanNotDefaultFailNoMessage() {
		Boolean referenceA = Boolean.TRUE;
		try
		{
			if(checker.isBooleanNotDefault(this, referenceA))
			{
				failer.failBooleanNotDefault(this, "referenceA");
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
	public void testBooleanNotDefaultFailMessage() {
		Boolean referenceA = Boolean.TRUE;
		try
		{
			if(checker.isBooleanNotDefault(this, referenceA))
			{
				failer.failBooleanNotDefault(this, "referenceA", "Extra info goes here");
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
	public void testBooleanNullFail() {
		Boolean referenceA = null;
		try
		{
			if(checker.isBooleanNotDefault(this, referenceA))
			{
				failer.failBooleanNotDefault(this, "referenceA");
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
	public void testBooleanDefaultNoFail() {
		Boolean referenceA = Boolean.FALSE;
		if(checker.isBooleanNotDefault(this, referenceA))
		{
			failer.failBooleanNotDefault(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testBooleanDefaultChangedNoFail() {
		Boolean referenceA = Boolean.TRUE;
		checker.setBooleanDefault(referenceA);
		if(checker.isBooleanNotDefault(this, referenceA))
		{
			failer.failBooleanNotDefault(this, "referenceA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*BooleanNotDefaultTest.testBooleanNullFail: Boolean 'referenceA'(null) is NOT default(false).*

*BooleanNotDefaultTest.testBooleanNotDefaultFailMessage: Boolean 'referenceA'(true) is NOT default(false). Extra info goes here.*

*BooleanNotDefaultTest.testBooleanNotDefaultFailNoMessage: Boolean 'referenceA'(true) is NOT default(false).*
