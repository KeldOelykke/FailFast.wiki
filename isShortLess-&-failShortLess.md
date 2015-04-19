[ShortLessTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/shorts/ShortLessTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		short valueA = 123;
		short valueB = 124;
		try
		{
			if(checker.isShortLess(this, valueA, valueB))
			{
				failer.failShortLess(this, "valueA", "valueB");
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
			if(checker.isShortLess(this, valueA, valueB))
			{
				failer.failShortLess(this, "valueA", "valueB", "Extra info goes here");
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
		short valueA = 124;
		short valueB = 123;
		if(checker.isShortLess(this, valueA, valueB))
		{
			failer.failShortLess(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ShortLessTest.testComparableLessFailMessage: Short 'valueA'(123) is less than Short 'valueB'(124). Extra info goes here.*

*ShortLessTest.testComparableLessFailNoMessage: Short 'valueA'(123) is less than Short 'valueB'(124).*