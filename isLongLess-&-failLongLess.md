[LongLessTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/longs/LongLessTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		long valueA = 123;
		long valueB = 124;
		try
		{
			if(checker.isLongLess(this, valueA, valueB))
			{
				failer.failLongLess(this, "valueA", "valueB");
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
		long valueA = 123;
		long valueB = 124;
		try
		{
			if(checker.isLongLess(this, valueA, valueB))
			{
				failer.failLongLess(this, "valueA", "valueB", "Extra info goes here");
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
		long valueA = 124;
		long valueB = 123;
		if(checker.isLongLess(this, valueA, valueB))
		{
			failer.failLongLess(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*LongLessTest.testComparableLessFailMessage: Long 'valueA'(123) is less than Long 'valueB'(124). Extra info goes here.*

*LongLessTest.testComparableLessFailNoMessage: Long 'valueA'(123) is less than Long 'valueB'(124).*