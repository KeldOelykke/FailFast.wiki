[DateEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/dates/DateEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectEqualsFailNoMessage() {
		Date valueA = new Date(123000);
		Date valueB = valueA;
		try
		{
			if(checker.isDateEquals(this, valueA, valueB))
			{
				failer.failDateEquals(this, "valueA", "valueB");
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
		Date valueA = new Date(123000);
		Date valueB = valueA;
		try
		{
			if(checker.isDateEquals(this, valueA, valueB))
			{
				failer.failDateEquals(this, "valueA", "valueB", "Extra info goes here");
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
		Date valueA = new Date(124000);
		Date valueB = new Date(123000);
		if(checker.isDateEquals(this, valueA, valueB))
		{
			failer.failDateEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DateEqualsTest.testObjectEqualsFailNoMessage: Date 'valueA'(Thu Jan 01 01:02:03 CET 1970) is equal to Date 'valueB'(Thu Jan 01 01:02:03 CET 1970).*

*DateEqualsTest.testObjectEqualsFailMessage: Date 'valueA'(Thu Jan 01 01:02:03 CET 1970) is equal to Date 'valueB'(Thu Jan 01 01:02:03 CET 1970). Extra info goes here.*