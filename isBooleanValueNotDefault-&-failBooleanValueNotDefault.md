[BooleanValueNotDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/booleans/BooleanValueNotDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testBooleanValueNotDefaultFailNoMessage() {
		boolean valueA = true;
		try
		{
			if(checker.isBooleanValueNotDefault(this, valueA))
			{
				failer.failBooleanValueNotDefault(this, "valueA");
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
	public void testBooleanValueNotDefaultFailMessage() {
		boolean valueA = true;
		try
		{
			if(checker.isBooleanValueNotDefault(this, valueA))
			{
				failer.failBooleanValueNotDefault(this, "valueA", "Extra info goes here");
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
	public void testBooleanValueDefaultNoFail() {
		boolean valueA = false;
		if(checker.isBooleanValueNotDefault(this, valueA))
		{
			failer.failBooleanValueNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testBooleanValueDefaultChangedNoFail() {
		boolean valueA = true;
		checker.setBooleanValueDefault(valueA);
		if(checker.isBooleanValueNotDefault(this, valueA))
		{
			failer.failBooleanValueNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*BooleanValueNotDefaultTest.testBooleanValueNotDefaultFailMessage: boolean 'valueA'(true) is NOT default(false). Extra info goes here.*

*BooleanValueNotDefaultTest.testBooleanValueNotDefaultFailNoMessage: boolean 'valueA'(true) is NOT default(false).*