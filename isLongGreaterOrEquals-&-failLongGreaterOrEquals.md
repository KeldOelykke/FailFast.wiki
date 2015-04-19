[LongGreaterOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/longs/LongGreaterOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		long valueA = 125;
		long valueB = 124;
		try
		{
			if(checker.isLongGreaterOrEquals(this, valueA, valueB))
			{
				failer.failLongGreaterOrEquals(this, "valueA", "valueB");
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
		long valueA = 124;
		long valueB = -124;
		try
		{
			if(checker.isLongGreaterOrEquals(this, valueA, valueB))
			{
				failer.failLongGreaterOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
		long valueA = -124;
		long valueB = -124;
		try
		{
			if(checker.isLongGreaterOrEquals(this, valueA, valueB))
			{
				failer.failLongGreaterOrEquals(this, "valueA", "valueB");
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
		long valueA = 125;
		long valueB = 125;
		try
		{
			if(checker.isLongGreaterOrEquals(this, valueA, valueB))
			{
				failer.failLongGreaterOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
		long valueA = 122;
		long valueB = 123;
		if(checker.isLongGreaterOrEquals(this, valueA, valueB))
		{
			failer.failLongGreaterOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}


***

*LongGreaterOrEqualsTest.testComparableEqualsFailNoMessage: Long 'valueA'(-124) is greater than or equal to Long 'valueB'(-124).*

*LongGreaterOrEqualsTest.testComparableGreaterFailMessage: Long 'valueA'(124) is greater than or equal to Long 'valueB'(-124). Extra info goes here.*

*LongGreaterOrEqualsTest.testComparableEqualsFailMessage: Long 'valueA'(125) is greater than or equal to Long 'valueB'(125). Extra info goes here.*

*LongGreaterOrEqualsTest.testComparableGreaterFailNoMessage: Long 'valueA'(125) is greater than or equal to Long 'valueB'(124).*