[DoubleGreaterOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/doubles/DoubleGreaterOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		double valueA = 0.125d;
		double valueB = 0.124d;
		try
		{
			if(checker.isDoubleGreaterOrEquals(this, valueA, valueB))
			{
				failer.failDoubleGreaterOrEquals(this, "valueA", "valueB");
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
		double valueA = 0.124d;
		double valueB = -0.124d;
		try
		{
			if(checker.isDoubleGreaterOrEquals(this, valueA, valueB))
			{
				failer.failDoubleGreaterOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
		double valueA = -0.124d;
		double valueB = -0.124d;
		try
		{
			if(checker.isDoubleGreaterOrEquals(this, valueA, valueB))
			{
				failer.failDoubleGreaterOrEquals(this, "valueA", "valueB");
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
		double valueA = 0.125d;
		double valueB = 0.125d;
		try
		{
			if(checker.isDoubleGreaterOrEquals(this, valueA, valueB))
			{
				failer.failDoubleGreaterOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
		double valueA = 0.122d;
		double valueB = 0.123d;
		if(checker.isDoubleGreaterOrEquals(this, valueA, valueB))
		{
			failer.failDoubleGreaterOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DoubleGreaterOrEqualsTest.testComparableEqualsFailNoMessage: Double 'valueA'(-0.124) is greater than or equal to Double 'valueB'(-0.124).*

*DoubleGreaterOrEqualsTest.testComparableGreaterFailMessage: Double 'valueA'(0.124) is greater than or equal to Double 'valueB'(-0.124). Extra info goes here.*

*DoubleGreaterOrEqualsTest.testComparableEqualsFailMessage: Double 'valueA'(0.125) is greater than or equal to Double 'valueB'(0.125). Extra info goes here.*

*DoubleGreaterOrEqualsTest.testComparableGreaterFailNoMessage: Double 'valueA'(0.125) is greater than or equal to Double 'valueB'(0.124).*
