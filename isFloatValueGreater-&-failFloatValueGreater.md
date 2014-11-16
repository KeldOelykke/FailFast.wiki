[FloatValueGreaterTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/floats/FloatValueGreaterTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testFloatValueGreaterFailNoMessage() {
		float valueA = 0.125f;
		float valueB = 0.124f;
		try
		{
			if(checker.isFloatValueGreater(this, valueA, valueB))
			{
				failer.failFloatValueGreater(this, "valueA", "valueB");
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
	public void testFloatValueGreaterFailMessage() {
		float valueA = 0.125f;
		float valueB = 0.124f;
		try
		{
			if(checker.isFloatValueGreater(this, valueA, valueB))
			{
				failer.failFloatValueGreater(this, "valueA", "valueB", "Extra info goes here");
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
	public void testFloatValueGreaterNoFail() {
		float valueA = 0.122f;
		float valueB = 0.123f;
		if(checker.isFloatValueGreater(this, valueA, valueB))
		{
			failer.failFloatValueGreater(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*FloatValueGreaterTest.testFloatValueGreaterFailNoMessage: float 'valueA'(0.125) is greater than float 'valueB'(0.124).*

*FloatValueGreaterTest.testFloatValueGreaterFailMessage: float 'valueA'(0.125) is greater than float 'valueB'(0.124). Extra info goes here.*
