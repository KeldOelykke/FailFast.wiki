[ShortNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/shorts/ShortNotEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotEqualsFailNoMessage() {
		short valueA = 123;
		short valueB = 1234;
		try
		{
			if(checker.isShortNotEquals(this, valueA, valueB))
			{
				failer.failShortNotEquals(this, "valueA", "valueB");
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
		short valueA = 1234;
		short valueB = 123;
		try
		{
			if(checker.isShortNotEquals(this, valueA, valueB))
			{
				failer.failShortNotEquals(this, "valueA", "valueB", "Extra info goes here");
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
		short valueA = 1234;
		short valueB = valueA;
		if(checker.isShortNotEquals(this, valueA, valueB))
		{
			failer.failShortNotEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ShortNotEqualsTest.testObjectNotEqualsFailNoMessage: Short 'valueA'(123) is NOT equal to Short 'valueB'(1234).*

*ShortNotEqualsTest.testObjectNotEqualsFailMessage: Short 'valueA'(1234) is NOT equal to Short 'valueB'(123). Extra info goes here.*