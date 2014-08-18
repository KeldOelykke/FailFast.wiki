[BooleanValueDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/booleans/BooleanValueDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testBooleanValueDefaultFailNoMessage() {
		boolean valueA = false;
		try
		{
			if(checker.isBooleanValueDefault(this, valueA))
			{
				failer.failBooleanValueDefault(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testBooleanValueDefaultFailMessage() {
		boolean valueA = false;
		try
		{
			if(checker.isBooleanValueDefault(this, valueA))
			{
				failer.failBooleanValueDefault(this, "valueA", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testBooleanValueNotDefaultNoFail() {
		boolean valueA = true;
		if(checker.isBooleanValueDefault(this, valueA))
		{
			failer.failBooleanValueDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test(expected=FailFastException.class)
	public void testBooleanValueChangedDefaultFail() {
		boolean valueA = true;
		checker.setBooleanValueDefault(valueA);
		try
		{
			if(checker.isBooleanValueDefault(this, valueA))
			{
				failer.failBooleanValueDefault(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}