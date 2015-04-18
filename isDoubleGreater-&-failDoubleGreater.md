[DoubleGreaterTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/doubles/DoubleGreaterTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		double valueA = 0.125d;
		double valueB = 0.124d;
		try
		{
			if(checker.isDoubleGreater(this, valueA, valueB))
			{
				failer.failDoubleGreater(this, "valueA", "valueB");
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
		double valueA = 0.125d;
		double valueB = 0.124d;
		try
		{
			if(checker.isDoubleGreater(this, valueA, valueB))
			{
				failer.failDoubleGreater(this, "valueA", "valueB", "Extra info goes here");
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
		double valueA = 0.122d;
		double valueB = 0.123d;
		if(checker.isDoubleGreater(this, valueA, valueB))
		{
			failer.failDoubleGreater(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DoubleGreaterTest.testComparableGreaterFailMessage: Double 'valueA'(0.125) is greater than Double 'valueB'(0.124). Extra info goes here.*

*DoubleGreaterTest.testComparableGreaterFailNoMessage: Double 'valueA'(0.125) is greater than Double 'valueB'(0.124).*
