[LongEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/longs/LongEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectEqualsFailNoMessage() {
		long valueA = 123;
		long valueB = valueA;
		try
		{
			if(checker.isLongEquals(this, valueA, valueB))
			{
				failer.failLongEquals(this, "valueA", "valueB");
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
		long valueA = 1234;
		long valueB = valueA;
		try
		{
			if(checker.isLongEquals(this, valueA, valueB))
			{
				failer.failLongEquals(this, "valueA", "valueB", "Extra info goes here");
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
		long valueA = 1234;
		long valueB = 123;
		if(checker.isLongEquals(this, valueA, valueB))
		{
			failer.failLongEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*LongEqualsTest.testObjectEqualsFailNoMessage: Long 'valueA'(123) is equal to Long 'valueB'(123).*

*LongEqualsTest.testObjectEqualsFailMessage: Long 'valueA'(1234) is equal to Long 'valueB'(1234). Extra info goes here.*