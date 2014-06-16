[BooleanValueTrueTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/booleans/BooleanValueTrueTest.java):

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
				failer.failBooleanValueTrue(this, "valueA", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testBooleanValueTrueNoFail() {
		boolean valueA = false;
		if(checker.isBooleanValueTrue(this, valueA))
		{
			failer.failBooleanValueTrue(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}