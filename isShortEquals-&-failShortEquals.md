[ShortEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/shorts/ShortEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectEqualsFailNoMessage() {
		short valueA = 123;
		short valueB = valueA;
		try
		{
			if(checker.isShortEquals(this, valueA, valueB))
			{
				failer.failShortEquals(this, "valueA", "valueB");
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
		short valueA = 1234;
		short valueB = valueA;
		try
		{
			if(checker.isShortEquals(this, valueA, valueB))
			{
				failer.failShortEquals(this, "valueA", "valueB", "Extra info goes here");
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
		short valueA = 1234;
		short valueB = 123;
		if(checker.isShortEquals(this, valueA, valueB))
		{
			failer.failShortEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ShortEqualsTest.testObjectEqualsFailNoMessage: Short 'valueA'(123) is equal to Short 'valueB'(123).*

*ShortEqualsTest.testObjectEqualsFailMessage: Short 'valueA'(1234) is equal to Short 'valueB'(1234). Extra info goes here.*