[FloatNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/floats/FloatNotEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotEqualsFailNoMessage() {
		float valueA = 0.123f;
		float valueB = 0.1234f;
		try
		{
			if(checker.isFloatNotEquals(this, valueA, valueB))
			{
				failer.failFloatNotEquals(this, "valueA", "valueB");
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
	public void testObjectNotEqualsFailMessage() {
		float valueA = 0.1234f;
		float valueB = 0.123f;
		try
		{
			if(checker.isFloatNotEquals(this, valueA, valueB))
			{
				failer.failFloatNotEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testObjectNotEqualsNoFail() {
		float valueA = 0.1234f;
		float valueB = valueA;
		if(checker.isFloatNotEquals(this, valueA, valueB))
		{
			failer.failFloatNotEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}


***

*FloatNotEqualsTest.testObjectNotEqualsFailNoMessage: Float 'valueA'(0.123) is NOT equal to Float 'valueB'(0.1234).*

*FloatNotEqualsTest.testObjectNotEqualsFailMessage: Float 'valueA'(0.1234) is NOT equal to Float 'valueB'(0.123). Extra info goes here.*
