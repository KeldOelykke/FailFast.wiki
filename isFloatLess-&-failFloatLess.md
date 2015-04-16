[FloatLessTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/floats/FloatLessTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		float valueA = 0.123f;
		float valueB = 0.124f;
		try
		{
			if(checker.isFloatLess(this, valueA, valueB))
			{
				failer.failFloatLess(this, "valueA", "valueB");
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
	public void testComparableLessFailMessage() {
		float valueA = 0.123f;
		float valueB = 0.124f;
		try
		{
			if(checker.isFloatLess(this, valueA, valueB))
			{
				failer.failFloatLess(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableLessNoFail() {
		float valueA = 0.124f;
		float valueB = 0.123f;
		if(checker.isFloatLess(this, valueA, valueB))
		{
			failer.failFloatLess(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*FloatLessTest.testComparableLessFailMessage: Float 'valueA'(0.123) is less than Float 'valueB'(0.124). Extra info goes here.*

*FloatLessTest.testComparableLessFailNoMessage: Float 'valueA'(0.123) is less than Float 'valueB'(0.124).*