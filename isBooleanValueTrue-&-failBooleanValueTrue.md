[BooleanValueTrueTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/booleans/BooleanValueTrueTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testBooleanTrueFailNoMessage() {
		Boolean referenceA = Boolean.TRUE;
		try
		{
			if(checker.isBooleanTrue(this, referenceA))
			{
				failer.failBooleanTrue(this, "referenceA");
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
	public void testBooleanTrueFailMessage() {
		Boolean referenceA = Boolean.TRUE;
		try
		{
			if(checker.isBooleanTrue(this, referenceA))
			{
				failer.failBooleanTrue(this, "referenceA", "Extra info goes here");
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
	public void testBooleanNullNoFail() {
		Boolean referenceA = null;
		if(checker.isBooleanTrue(this, referenceA))
		{
			failer.failBooleanTrue(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	@Test
	public void testBooleanFalseNoFail() {
		Boolean referenceA = Boolean.FALSE;
		if(checker.isBooleanTrue(this, referenceA))
		{
			failer.failBooleanTrue(this, "referenceA");
		}
		assertTrue("Expected referenceA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*BooleanTrueTest.testBooleanTrueFailMessage: Boolean 'referenceA'(true) is equal to 'Boolean.True'(true). Extra info goes here.*

*BooleanTrueTest.testBooleanTrueFailNoMessage: Boolean 'referenceA'(true) is equal to 'Boolean.True'(true).*