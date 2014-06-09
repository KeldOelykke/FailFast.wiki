[BooleanValueNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/booleans/BooleanValueNotEqualsTest.java):

	@Test(expected=FailFastException.class)
	public void testBooleanValueNotEqualsFailNoMessage() {
		boolean valueA = false;
		boolean valueB = true;
		try
		{
			if(checker.isBooleanValueNotEquals(this, valueA, valueB))
			{
				failer.failBooleanValueNotEquals(this, "valueA", "valueB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testBooleanValueNotEqualsFailMessage() {
		boolean valueA = true;
		boolean valueB = false;
		try
		{
			if(checker.isBooleanValueNotEquals(this, valueA, valueB))
			{
				failer.failBooleanValueNotEquals(this, "valueA", "valueB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testBooleanValueNotEqualsNoFail() {
		boolean valueA = true;
		boolean valueB = valueA;
		if(checker.isBooleanValueNotEquals(this, valueA, valueB))
		{
			failer.failBooleanValueNotEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}