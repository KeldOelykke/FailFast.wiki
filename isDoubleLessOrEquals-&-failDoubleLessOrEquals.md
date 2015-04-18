[DoubleLessOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/doubles/DoubleLessOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		double valueA = -0.123d;
		double valueB = 0.123d;
		try
		{
			if(checker.isDoubleLessOrEquals(this, valueA, valueB))
			{
				failer.failDoubleLessOrEquals(this, "valueA", "valueB");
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
		double valueA = 0.123d;
		double valueB = 0.124d;
		try
		{
			if(checker.isDoubleLessOrEquals(this, valueA, valueB))
			{
				failer.failDoubleLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
		double valueA = 0.124d;
		double valueB = 0.124d;
		try
		{
			if(checker.isDoubleLessOrEquals(this, valueA, valueB))
			{
				failer.failDoubleLessOrEquals(this, "valueA", "valueB");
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
		double valueA = -0.124d;
		double valueB = -0.124d;
		try
		{
			if(checker.isDoubleLessOrEquals(this, valueA, valueB))
			{
				failer.failDoubleLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
		double valueA = 0.124d;
		double valueB = 0.123d;
		if(checker.isDoubleLessOrEquals(this, valueA, valueB))
		{
			failer.failDoubleLessOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DoubleLessOrEqualsTest.testComparableEqualsFailNoMessage: Double 'valueA'(0.124) is less than or equal to Double 'valueB'(0.124).*

*DoubleLessOrEqualsTest.testComparableLessFailMessage: Double 'valueA'(0.123) is less than or equal to Double 'valueB'(0.124). Extra info goes here.*

*DoubleLessOrEqualsTest.testComparableEqualsFailMessage: Double 'valueA'(-0.124) is less than or equal to Double 'valueB'(-0.124). Extra info goes here.*

*DoubleLessOrEqualsTest.testComparableLessFailNoMessage: Double 'valueA'(-0.123) is less than or equal to Double 'valueB'(0.123).*
