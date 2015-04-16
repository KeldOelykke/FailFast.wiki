[FloatGreaterTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/floats/FloatGreaterTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		float valueA = 0.125f;
		float valueB = 0.124f;
		try
		{
			if(checker.isFloatGreater(this, valueA, valueB))
			{
				failer.failFloatGreater(this, "valueA", "valueB");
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
		float valueA = 0.125f;
		float valueB = 0.124f;
		try
		{
			if(checker.isFloatGreater(this, valueA, valueB))
			{
				failer.failFloatGreater(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableGreaterNoFail() {
		float valueA = 0.122f;
		float valueB = 0.123f;
		if(checker.isFloatGreater(this, valueA, valueB))
		{
			failer.failFloatGreater(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}


***

*FloatGreaterTest.testComparableGreaterFailMessage: Float 'valueA'(0.125) is greater than Float 'valueB'(0.124). Extra info goes here.*

*FloatGreaterTest.testComparableGreaterFailNoMessage: Float 'valueA'(0.125) is greater than Float 'valueB'(0.124).*
