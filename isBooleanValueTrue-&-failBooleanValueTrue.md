[BooleanValueTrueTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/booleans/BooleanValueTrueTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testBooleanValueTrueFailNoMessage() {
		boolean valueA = true;
		try
		{
			if(checker.isBooleanValueTrue(this, valueA))
			{
				failer.failBooleanValueTrue(this, "valueA");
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
	public void testBooleanValueTrueFailMessage() {
		boolean valueA = true;
		try
		{
			if(checker.isBooleanValueTrue(this, valueA))
			{
				failer.failBooleanValueTrue(this, "valueA", "Extra info goes here");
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
	public void testBooleanValueFalseNoFail() {
		boolean valueA = false;
		if(checker.isBooleanValueTrue(this, valueA))
		{
			failer.failBooleanValueTrue(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*BooleanValueTrueTest.testBooleanValueTrueFailNoMessage: boolean 'valueA'(true) is equal to true(true).*

*BooleanValueTrueTest.testBooleanValueTrueFailMessage: boolean 'valueA'(true) is equal to true(true). Extra info goes here.*