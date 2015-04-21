[DateNotEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/dates/DateNotEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotEqualsFailNoMessage() {
		Date valueA = new Date(123000);
		Date valueB = new Date(124000);
		try
		{
			if(checker.isDateNotEquals(this, valueA, valueB))
			{
				failer.failDateNotEquals(this, "valueA", "valueB");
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
		Date valueA = new Date(124000);
		Date valueB = new Date(123000);
		try
		{
			if(checker.isDateNotEquals(this, valueA, valueB))
			{
				failer.failDateNotEquals(this, "valueA", "valueB", "Extra info goes here");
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
		Date valueA = new Date(124000);
		Date valueB = valueA;
		if(checker.isDateNotEquals(this, valueA, valueB))
		{
			failer.failDateNotEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the not-equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DateNotEqualsTest.testObjectNotEqualsFailNoMessage: Date 'valueA'(Thu Jan 01 01:02:03 CET 1970) is NOT equal to Date 'valueB'(Thu Jan 01 01:02:04 CET 1970).*

*DateNotEqualsTest.testObjectNotEqualsFailMessage: Date 'valueA'(Thu Jan 01 01:02:04 CET 1970) is NOT equal to Date 'valueB'(Thu Jan 01 01:02:03 CET 1970). Extra info goes here.*