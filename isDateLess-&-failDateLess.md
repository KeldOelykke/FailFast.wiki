[DateLessTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/dates/DateLessTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		Date valueA = new Date(123000);
		Date valueB = new Date(124000);
		try
		{
			if(checker.isDateLess(this, valueA, valueB))
			{
				failer.failDateLess(this, "valueA", "valueB");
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
		Date valueA = new Date(123000);
		Date valueB = new Date(124000);
		try
		{
			if(checker.isDateLess(this, valueA, valueB))
			{
				failer.failDateLess(this, "valueA", "valueB", "Extra info goes here");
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
		Date valueA = new Date(124000);
		Date valueB = new Date(123000);
		if(checker.isDateLess(this, valueA, valueB))
		{
			failer.failDateLess(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DateLessTest.testComparableLessFailMessage: Date 'valueA'(Thu Jan 01 01:02:03 CET 1970) is less than Date 'valueB'(Thu Jan 01 01:02:04 CET 1970). Extra info goes here.*

*DateLessTest.testComparableLessFailNoMessage: Date 'valueA'(Thu Jan 01 01:02:03 CET 1970) is less than Date 'valueB'(Thu Jan 01 01:02:04 CET 1970).*