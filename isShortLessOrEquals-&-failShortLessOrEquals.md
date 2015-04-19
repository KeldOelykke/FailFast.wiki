[ShortLessOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/shorts/ShortLessOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		short valueA = -123;
		short valueB = 123;
		try
		{
			if(checker.isShortLessOrEquals(this, valueA, valueB))
			{
				failer.failShortLessOrEquals(this, "valueA", "valueB");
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
		short valueA = 123;
		short valueB = 124;
		try
		{
			if(checker.isShortLessOrEquals(this, valueA, valueB))
			{
				failer.failShortLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
		short valueA = 124;
		short valueB = 124;
		try
		{
			if(checker.isShortLessOrEquals(this, valueA, valueB))
			{
				failer.failShortLessOrEquals(this, "valueA", "valueB");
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
		short valueA = -124;
		short valueB = -124;
		try
		{
			if(checker.isShortLessOrEquals(this, valueA, valueB))
			{
				failer.failShortLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
		short valueA = 124;
		short valueB = 123;
		if(checker.isShortLessOrEquals(this, valueA, valueB))
		{
			failer.failShortLessOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ShortLessOrEqualsTest.testComparableEqualsFailNoMessage: Short 'valueA'(124) is less than or equal to Short 'valueB'(124).*

*ShortLessOrEqualsTest.testComparableLessFailMessage: Short 'valueA'(123) is less than or equal to Short 'valueB'(124). Extra info goes here.*

*ShortLessOrEqualsTest.testComparableEqualsFailMessage: Short 'valueA'(-124) is less than or equal to Short 'valueB'(-124). Extra info goes here.*

*ShortLessOrEqualsTest.testComparableLessFailNoMessage: Short 'valueA'(-123) is less than or equal to Short 'valueB'(123).*