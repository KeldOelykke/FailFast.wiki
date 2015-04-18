[FloatLessOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/floats/FloatLessOrEqualsTest.java):

	
	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		float valueA = -0.123f;
		float valueB = 0.123f;
		try
		{
			if(checker.isFloatLessOrEquals(this, valueA, valueB))
			{
				failer.failFloatLessOrEquals(this, "valueA", "valueB");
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
			if(checker.isFloatLessOrEquals(this, valueA, valueB))
			{
				failer.failFloatLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
		float valueA = 0.124f;
		float valueB = 0.124f;
		try
		{
			if(checker.isFloatLessOrEquals(this, valueA, valueB))
			{
				failer.failFloatLessOrEquals(this, "valueA", "valueB");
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
		float valueA = -0.124f;
		float valueB = -0.124f;
		try
		{
			if(checker.isFloatLessOrEquals(this, valueA, valueB))
			{
				failer.failFloatLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableLessOrEqualsNoFail() {
		float valueA = 0.124f;
		float valueB = 0.123f;
		if(checker.isFloatLessOrEquals(this, valueA, valueB))
		{
			failer.failFloatLessOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*FloatLessOrEqualsTest.testComparableEqualsFailNoMessage: Float 'valueA'(0.124) is less than or equal to Float 'valueB'(0.124).*

*FloatLessOrEqualsTest.testComparableLessFailMessage: Float 'valueA'(0.123) is less than or equal to Float 'valueB'(0.124). Extra info goes here.*

*FloatLessOrEqualsTest.testComparableEqualsFailMessage: Float 'valueA'(-0.124) is less than or equal to Float 'valueB'(-0.124). Extra info goes here.*

*FloatLessOrEqualsTest.testComparableLessFailNoMessage: Float 'valueA'(-0.123) is less than or equal to Float 'valueB'(0.123).*
