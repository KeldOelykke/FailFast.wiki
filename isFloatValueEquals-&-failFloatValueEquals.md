[FloatValueEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/floats/FloatValueEqualsTest.java):

	@Test(expected=FailFastException.class)
	public void testFloatValueEqualsFailNoMessage() {
		float valueA = 0.123f;
		float valueB = valueA;
		try
		{
			if(checker.isFloatValueEquals(this, valueA, valueB))
			{
				failer.failFloatValueEquals(this, "valueA", "valueB");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testFloatValueEqualsFailMessage() {
		float valueA = 0.1234f;
		float valueB = valueA;
		try
		{
			if(checker.isFloatValueEquals(this, valueA, valueB))
			{
				failer.failFloatValueEquals(this, "valueA", "valueB", "additional info");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			throw failFastException;
		}
	}
	
	@Test
	public void testFloatValueEqualsNoFail() {
		float valueA = 0.1234f;
		float valueB = 0.123f;
		if(checker.isFloatValueEquals(this, valueA, valueB))
		{
			failer.failFloatValueEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}