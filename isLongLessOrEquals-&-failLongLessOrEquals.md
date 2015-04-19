[LongLessOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/longs/LongLessOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		long valueA = -123;
		long valueB = 123;
		try
		{
			if(checker.isLongLessOrEquals(this, valueA, valueB))
			{
				failer.failLongLessOrEquals(this, "valueA", "valueB");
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
			if(checker.isLongLessOrEquals(this, valueA, valueB))
			{
				failer.failLongLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
		long valueA = 124;
		long valueB = 124;
		try
		{
			if(checker.isLongLessOrEquals(this, valueA, valueB))
			{
				failer.failLongLessOrEquals(this, "valueA", "valueB");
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
		long valueA = -124;
		long valueB = -124;
		try
		{
			if(checker.isLongLessOrEquals(this, valueA, valueB))
			{
				failer.failLongLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
		long valueA = 124;
		long valueB = 123;
		if(checker.isLongLessOrEquals(this, valueA, valueB))
		{
			failer.failLongLessOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*LongLessOrEqualsTest.testComparableEqualsFailNoMessage: Long 'valueA'(124) is less than or equal to Long 'valueB'(124).*

*LongLessOrEqualsTest.testComparableLessFailMessage: Long 'valueA'(123) is less than or equal to Long 'valueB'(124). Extra info goes here.*

*LongLessOrEqualsTest.testComparableEqualsFailMessage: Long 'valueA'(-124) is less than or equal to Long 'valueB'(-124). Extra info goes here.*

*LongLessOrEqualsTest.testComparableLessFailNoMessage: Long 'valueA'(-123) is less than or equal to Long 'valueB'(123).*