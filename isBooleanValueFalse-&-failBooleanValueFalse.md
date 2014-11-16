[BooleanValueFalseTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/booleans/BooleanValueFalseTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testBooleanValueFalseFailNoMessage() {
		boolean valueA = false;
		try
		{
			if(checker.isBooleanValueFalse(this, valueA))
			{
				failer.failBooleanValueFalse(this, "valueA");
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
	public void testBooleanValueFalseFailMessage() {
		boolean valueA = false;
		try
		{
			if(checker.isBooleanValueFalse(this, valueA))
			{
				failer.failBooleanValueFalse(this, "valueA", "Extra info goes here");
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
	public void testBooleanValueTrueNoFail() {
		boolean valueA = true;
		if(checker.isBooleanValueFalse(this, valueA))
		{
			failer.failBooleanValueFalse(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*BooleanValueFalseTest.testBooleanValueFalseFailMessage: boolean 'valueA'(false) is false(false). Extra info goes here.*

*BooleanValueFalseTest.testBooleanValueFalseFailNoMessage: boolean 'valueA'(false) is false(false).
*