[IntegerLessOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/integers/IntegerLessOrEqualsTest.java):


	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		int valueA = -123;
		int valueB = 123;
		try
		{
			if(checker.isIntegerLessOrEquals(this, valueA, valueB))
			{
				failer.failIntegerLessOrEquals(this, "valueA", "valueB");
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
		int valueA = 123;
		int valueB = 124;
		try
		{
			if(checker.isIntegerLessOrEquals(this, valueA, valueB))
			{
				failer.failIntegerLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
		int valueA = 124;
		int valueB = 124;
		try
		{
			if(checker.isIntegerLessOrEquals(this, valueA, valueB))
			{
				failer.failIntegerLessOrEquals(this, "valueA", "valueB");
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
		int valueA = -124;
		int valueB = -124;
		try
		{
			if(checker.isIntegerLessOrEquals(this, valueA, valueB))
			{
				failer.failIntegerLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
		int valueA = 124;
		int valueB = 123;
		if(checker.isIntegerLessOrEquals(this, valueA, valueB))
		{
			failer.failIntegerLessOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*IntegerLessOrEqualsTest.testComparableEqualsFailNoMessage: Integer 'valueA'(124) is less than or equal to Integer 'valueB'(124).*

*IntegerLessOrEqualsTest.testComparableLessFailMessage: Integer 'valueA'(123) is less than or equal to Integer 'valueB'(124). Extra info goes here.*

*IntegerLessOrEqualsTest.testComparableEqualsFailMessage: Integer 'valueA'(-124) is less than or equal to Integer 'valueB'(-124). Extra info goes here.*

*IntegerLessOrEqualsTest.testComparableLessFailNoMessage: Integer 'valueA'(-123) is less than or equal to Integer 'valueB'(123).*