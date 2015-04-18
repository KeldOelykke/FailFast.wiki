[FloatGreaterOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/floats/FloatGreaterOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		float valueA = 0.125f;
		float valueB = 0.124f;
		try
		{
			if(checker.isFloatGreaterOrEquals(this, valueA, valueB))
			{
				failer.failFloatGreaterOrEquals(this, "valueA", "valueB");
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
	public void testComparableGreaterFailMessage() {
		float valueA = 0.124f;
		float valueB = -0.124f;
		try
		{
			if(checker.isFloatGreaterOrEquals(this, valueA, valueB))
			{
				failer.failFloatGreaterOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableEqualsFailNoMessage() {
		float valueA = -0.124f;
		float valueB = -0.124f;
		try
		{
			if(checker.isFloatGreaterOrEquals(this, valueA, valueB))
			{
				failer.failFloatGreaterOrEquals(this, "valueA", "valueB");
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
	public void testComparableEqualsFailMessage() {
		float valueA = 0.125f;
		float valueB = 0.125f;
		try
		{
			if(checker.isFloatGreaterOrEquals(this, valueA, valueB))
			{
				failer.failFloatGreaterOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableGreaterOrEqualsNoFail() {
		float valueA = 0.122f;
		float valueB = 0.123f;
		if(checker.isFloatGreaterOrEquals(this, valueA, valueB))
		{
			failer.failFloatGreaterOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*FloatGreaterOrEqualsTest.testComparableEqualsFailNoMessage: Float 'valueA'(-0.124) is greater than or equal to Float 'valueB'(-0.124).*

*FloatGreaterOrEqualsTest.testComparableGreaterFailMessage: Float 'valueA'(0.124) is greater than or equal to Float 'valueB'(-0.124). Extra info goes here.*

*FloatGreaterOrEqualsTest.testComparableEqualsFailMessage: Float 'valueA'(0.125) is greater than or equal to Float 'valueB'(0.125). Extra info goes here.*

*FloatGreaterOrEqualsTest.testComparableGreaterFailNoMessage: Float 'valueA'(0.125) is greater than or equal to Float 'valueB'(0.124).*