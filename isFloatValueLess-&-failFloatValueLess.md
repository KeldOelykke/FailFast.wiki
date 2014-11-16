[FloatValueLessTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/floats/FloatValueLessTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testFloatValueLessFailNoMessage() {
		float valueA = 0.123f;
		float valueB = 0.124f;
		try
		{
			if(checker.isFloatValueLess(this, valueA, valueB))
			{
				failer.failFloatValueLess(this, "valueA", "valueB");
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
	public void testFloatValueLessFailMessage() {
		float valueA = 0.123f;
		float valueB = 0.124f;
		try
		{
			if(checker.isFloatValueLess(this, valueA, valueB))
			{
				failer.failFloatValueLess(this, "valueA", "valueB", "Extra info goes here");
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
	public void testFloatValueLessNoFail() {
		float valueA = 0.124f;
		float valueB = 0.123f;
		if(checker.isFloatValueLess(this, valueA, valueB))
		{
			failer.failFloatValueLess(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*FloatValueLessTest.testFloatValueLessFailMessage: float 'valueA'(0.123) is less than float 'valueB'(0.124). Extra info goes here.*

*FloatValueLessTest.testFloatValueLessFailNoMessage: float 'valueA'(0.123) is less than float 'valueB'(0.124).*