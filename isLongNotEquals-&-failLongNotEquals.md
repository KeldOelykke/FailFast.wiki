[LongNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/longs/LongNotEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotEqualsFailNoMessage() {
		long valueA = 123;
		long valueB = 1234;
		try
		{
			if(checker.isLongNotEquals(this, valueA, valueB))
			{
				failer.failLongNotEquals(this, "valueA", "valueB");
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
		long valueA = 1234;
		long valueB = 123;
		try
		{
			if(checker.isLongNotEquals(this, valueA, valueB))
			{
				failer.failLongNotEquals(this, "valueA", "valueB", "Extra info goes here");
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
		long valueA = 1234;
		long valueB = valueA;
		if(checker.isLongNotEquals(this, valueA, valueB))
		{
			failer.failLongNotEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*LongNotEqualsTest.testObjectNotEqualsFailNoMessage: Long 'valueA'(123) is NOT equal to Long 'valueB'(1234).*

*LongNotEqualsTest.testObjectNotEqualsFailMessage: Long 'valueA'(1234) is NOT equal to Long 'valueB'(123). Extra info goes here.*