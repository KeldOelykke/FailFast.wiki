[LongGreaterTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/longs/LongGreaterTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		long valueA = 125;
		long valueB = 124;
		try
		{
			if(checker.isLongGreater(this, valueA, valueB))
			{
				failer.failLongGreater(this, "valueA", "valueB");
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
		long valueA = 125;
		long valueB = 124;
		try
		{
			if(checker.isLongGreater(this, valueA, valueB))
			{
				failer.failLongGreater(this, "valueA", "valueB", "Extra info goes here");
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
		long valueA = 122;
		long valueB = 123;
		if(checker.isLongGreater(this, valueA, valueB))
		{
			failer.failLongGreater(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*LongGreaterTest.testComparableGreaterFailMessage: Long 'valueA'(125) is greater than Long 'valueB'(124). Extra info goes here.*

*LongGreaterTest.testComparableGreaterFailNoMessage: Long 'valueA'(125) is greater than Long 'valueB'(124).*