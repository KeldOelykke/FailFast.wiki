[IntegerLessTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/integers/IntegerLessTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		int valueA = 123;
		int valueB = 124;
		try
		{
			if(checker.isIntegerLess(this, valueA, valueB))
			{
				failer.failIntegerLess(this, "valueA", "valueB");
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
			if(checker.isIntegerLess(this, valueA, valueB))
			{
				failer.failIntegerLess(this, "valueA", "valueB", "Extra info goes here");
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
		int valueA = 124;
		int valueB = 123;
		if(checker.isIntegerLess(this, valueA, valueB))
		{
			failer.failIntegerLess(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}


***

*IntegerLessTest.testComparableLessFailMessage: Integer 'valueA'(123) is less than Integer 'valueB'(124). Extra info goes here.*

*IntegerLessTest.testComparableLessFailNoMessage: Integer 'valueA'(123) is less than Integer 'valueB'(124).*