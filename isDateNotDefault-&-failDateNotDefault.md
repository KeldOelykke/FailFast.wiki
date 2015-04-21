[DateNotDefaultTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/dates/DateNotDefaultTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotDefaultFailNoMessage() {
		Date valueA = new Date(1000);
		try
		{
			if(checker.isDateNotDefault(this, valueA))
			{
				failer.failDateNotDefault(this, "valueA");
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
	public void testObjectNotDefaultFailMessage() {
		Date valueA = new Date(1000);
		try
		{
			if(checker.isDateNotDefault(this, valueA))
			{
				failer.failDateNotDefault(this, "valueA", "Extra info goes here");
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
	public void testObjectNullFail() {
		Date referenceA = null;
		try
		{
			if(checker.isDateNotDefault(this, referenceA))
			{
				failer.failDateNotDefault(this, "referenceA");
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
	public void testObjectDefaultNoFail() {
		Date valueA = new Date(0);
		if(checker.isDateNotDefault(this, valueA))
		{
			failer.failDateNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}
	
	@Test
	public void testObjectDefaultChangedNoFail() {
		Date valueA = new Date(1000);
		checker.setDateDefault(valueA);
		if(checker.isDateNotDefault(this, valueA))
		{
			failer.failDateNotDefault(this, "valueA");
		}
		assertTrue("Expected valueA not to pass the check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DateNotDefaultTest.testObjectNotDefaultFailNoMessage: Date 'valueA'(Thu Jan 01 01:00:01 CET 1970) is NOT default(Thu Jan 01 01:00:00 CET 1970).*

*DateNotDefaultTest.testObjectNotDefaultFailMessage: Date 'valueA'(Thu Jan 01 01:00:01 CET 1970) is NOT default(Thu Jan 01 01:00:00 CET 1970). Extra info goes here.*

*DateNotDefaultTest.testObjectNullFail: Date 'referenceA'(null) is NOT default(Thu Jan 01 01:00:00 CET 1970).*