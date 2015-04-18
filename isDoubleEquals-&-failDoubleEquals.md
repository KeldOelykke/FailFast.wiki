[DoubleEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/doubles/DoubleEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectEqualsFailNoMessage() {
		double valueA = 0.123d;
		double valueB = valueA;
		try
		{
			if(checker.isDoubleEquals(this, valueA, valueB))
			{
				failer.failDoubleEquals(this, "valueA", "valueB");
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
	public void testObjectEqualsFailMessage() {
		double valueA = 0.1234d;
		double valueB = valueA;
		try
		{
			if(checker.isDoubleEquals(this, valueA, valueB))
			{
				failer.failDoubleEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testObjectEqualsNoFail() {
		double valueA = 0.1234d;
		double valueB = 0.123d;
		if(checker.isDoubleEquals(this, valueA, valueB))
		{
			failer.failDoubleEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DoubleEqualsTest.testObjectEqualsFailNoMessage: Double 'valueA'(0.123) is equal to Double 'valueB'(0.123).*

*DoubleEqualsTest.testObjectEqualsFailMessage: Double 'valueA'(0.1234) is equal to Double 'valueB'(0.1234). Extra info goes here.*
