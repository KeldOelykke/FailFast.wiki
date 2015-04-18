[DoubleNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/doubles/DoubleNotEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotEqualsFailNoMessage() {
		double valueA = 0.123d;
		double valueB = 0.1234d;
		try
		{
			if(checker.isDoubleNotEquals(this, valueA, valueB))
			{
				failer.failDoubleNotEquals(this, "valueA", "valueB");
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
		double valueA = 0.1234d;
		double valueB = 0.123d;
		try
		{
			if(checker.isDoubleNotEquals(this, valueA, valueB))
			{
				failer.failDoubleNotEquals(this, "valueA", "valueB", "Extra info goes here");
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
		double valueA = 0.1234d;
		double valueB = valueA;
		if(checker.isDoubleNotEquals(this, valueA, valueB))
		{
			failer.failDoubleNotEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DoubleNotEqualsTest.testObjectNotEqualsFailNoMessage: Double 'valueA'(0.123) is NOT equal to Double 'valueB'(0.1234).*

*DoubleNotEqualsTest.testObjectNotEqualsFailMessage: Double 'valueA'(0.1234) is NOT equal to Double 'valueB'(0.123). Extra info goes here.*
