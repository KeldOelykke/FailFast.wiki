[DateGreaterTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/dates/DateGreaterTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableGreaterFailNoMessage() {
		Date valueA = new Date(125000);
		Date valueB = new Date(124000);
		try
		{
			if(checker.isDateGreater(this, valueA, valueB))
			{
				failer.failDateGreater(this, "valueA", "valueB");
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
		Date valueA = new Date(125000);
		Date valueB = new Date(124000);
		try
		{
			if(checker.isDateGreater(this, valueA, valueB))
			{
				failer.failDateGreater(this, "valueA", "valueB", "Extra info goes here");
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
	public void testComparableGreaterNoFail() {
		Date valueA = new Date(122000);
		Date valueB = new Date(123000);
		if(checker.isDateGreater(this, valueA, valueB))
		{
			failer.failDateGreater(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}


***

*DateGreaterTest.testComparableGreaterFailMessage: Date 'valueA'(Thu Jan 01 01:02:05 CET 1970) is greater than Date 'valueB'(Thu Jan 01 01:02:04 CET 1970). Extra info goes here.*

*DateGreaterTest.testComparableGreaterFailNoMessage: Date 'valueA'(Thu Jan 01 01:02:05 CET 1970) is greater than Date 'valueB'(Thu Jan 01 01:02:04 CET 1970).*