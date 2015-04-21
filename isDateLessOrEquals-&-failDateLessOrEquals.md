[DateLessOrEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/dates/DateLessOrEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableLessFailNoMessage() {
		Date valueA = new Date(122000);
		Date valueB = new Date(123000);
		try
		{
			if(checker.isDateLessOrEquals(this, valueA, valueB))
			{
				failer.failDateLessOrEquals(this, "valueA", "valueB");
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
			if(checker.isDateLessOrEquals(this, valueA, valueB))
			{
				failer.failDateLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
		Date valueA = new Date(124000);
		Date valueB = new Date(124000);
		try
		{
			if(checker.isDateLessOrEquals(this, valueA, valueB))
			{
				failer.failDateLessOrEquals(this, "valueA", "valueB");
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
		Date valueA = new Date(124000);
		Date valueB = new Date(124000);
		try
		{
			if(checker.isDateLessOrEquals(this, valueA, valueB))
			{
				failer.failDateLessOrEquals(this, "valueA", "valueB", "Extra info goes here");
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
		Date valueA = new Date(124000);
		Date valueB = new Date(123000);
		if(checker.isDateLessOrEquals(this, valueA, valueB))
		{
			failer.failDateLessOrEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DateLessOrEqualsTest.testComparableEqualsFailNoMessage: Date 'valueA'(Thu Jan 01 01:02:04 CET 1970) is less than or equal to Date 'valueB'(Thu Jan 01 01:02:04 CET 1970).*

*DateLessOrEqualsTest.testComparableLessFailMessage: Date 'valueA'(Thu Jan 01 01:02:03 CET 1970) is less than or equal to Date 'valueB'(Thu Jan 01 01:02:04 CET 1970). Extra info goes here.*

*DateLessOrEqualsTest.testComparableEqualsFailMessage: Date 'valueA'(Thu Jan 01 01:02:04 CET 1970) is less than or equal to Date 'valueB'(Thu Jan 01 01:02:04 CET 1970). Extra info goes here.*

*DateLessOrEqualsTest.testComparableLessFailNoMessage: Date 'valueA'(Thu Jan 01 01:02:02 CET 1970) is less than or equal to Date 'valueB'(Thu Jan 01 01:02:03 CET 1970).*