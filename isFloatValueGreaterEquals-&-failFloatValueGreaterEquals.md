[FloatValueGreaterEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/floats/FloatValueGreaterEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testFloatValueGreaterFailNoMessage() {
		float valueA = 0.125f;
		float valueB = 0.124f;
		try
		{
			if(checker.isFloatValueGreaterEquals(this, valueA, valueB))
			{
				failer.failFloatValueGreaterEquals(this, "valueA", "valueB");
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
		float valueA = 0.124f;
		float valueB = -0.124f;
		try
		{
			if(checker.isFloatValueGreaterEquals(this, valueA, valueB))
			{
				failer.failFloatValueGreaterEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testFloatValueEqualsFailNoMessage() {
		float valueA = -0.124f;
		float valueB = -0.124f;
		try
		{
			if(checker.isFloatValueGreaterEquals(this, valueA, valueB))
			{
				failer.failFloatValueGreaterEquals(this, "valueA", "valueB");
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
	public void testFloatValueEqualsFailMessage() {
		float valueA = 0.125f;
		float valueB = 0.125f;
		try
		{
			if(checker.isFloatValueGreaterEquals(this, valueA, valueB))
			{
				failer.failFloatValueGreaterEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testFloatValueGreaterEqualsNoFail() {
		float valueA = 0.122f;
		float valueB = 0.123f;
		if(checker.isFloatValueGreaterEquals(this, valueA, valueB))
		{
			failer.failFloatValueGreaterEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*FloatValueGreaterEqualsTest.testFloatValueGreaterFailNoMessage: float 'valueA'(0.125) is greater than or equal to float 'valueB'(0.124).*

*FloatValueGreaterEqualsTest.testFloatValueEqualsFailMessage: float 'valueA'(0.125) is greater than or equal to float 'valueB'(0.125). Extra info goes here.*

*FloatValueGreaterEqualsTest.testFloatValueGreaterFailMessage: float 'valueA'(0.124) is greater than or equal to float 'valueB'(-0.124). Extra info goes here.*

*FloatValueGreaterEqualsTest.testFloatValueEqualsFailNoMessage: float 'valueA'(-0.124) is greater than or equal to float 'valueB'(-0.124).*