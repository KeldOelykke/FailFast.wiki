[BooleanValueFalseTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/booleans/BooleanValueFalseTest.java):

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
				failer.failBooleanValueFalse(this, "valueA", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testBooleanValueFalseNoFail() {
		boolean valueA = true;
		if(checker.isBooleanValueFalse(this, valueA))
		{
			failer.failBooleanValueFalse(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
