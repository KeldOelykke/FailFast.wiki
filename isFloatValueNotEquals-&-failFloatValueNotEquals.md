[FloatValueNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/floats/FloatValueNotEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testFloatValueNotEqualsFailNoMessage() {
		float valueA = 0.123f;
		float valueB = 0.1234f;
		try
		{
			if(checker.isFloatValueNotEquals(this, valueA, valueB))
			{
				failer.failFloatValueNotEquals(this, "valueA", "valueB");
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
	public void testFloatValueNotEqualsFailMessage() {
		float valueA = 0.1234f;
		float valueB = 0.123f;
		try
		{
			if(checker.isFloatValueNotEquals(this, valueA, valueB))
			{
				failer.failFloatValueNotEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testFloatValueNotEqualsNoFail() {
		float valueA = 0.1234f;
		float valueB = valueA;
		if(checker.isFloatValueNotEquals(this, valueA, valueB))
		{
			failer.failFloatValueNotEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*FloatValueNotEqualsTest.testFloatValueNotEqualsFailMessage: float 'valueA'(0.1234) is NOT equal to float 'valueB'(0.123). Extra info goes here.*

*FloatValueNotEqualsTest.testFloatValueNotEqualsFailNoMessage: float 'valueA'(0.123) is NOT equal to float 'valueB'(0.1234).*
