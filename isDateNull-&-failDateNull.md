[DateNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/dates/DateNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNullFailNoMessage() {
		Date referenceNull = null;
		try
		{
			if(checker.isDateNull(this, referenceNull))
			{
				failer.failDateNull(this, "referenceNull");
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
	public void testObjectNullFailMessage() {
		Date referenceNull = null;
		try
		{
			if(checker.isDateNull(this, referenceNull))
			{
				failer.failDateNull(this, "referenceNull", "Extra info goes here");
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
	public void testObjectNotNullNoFail() {
		Date referenceNotNull = new Date();
		if(checker.isDateNull(this, referenceNotNull))
		{
			failer.failDateNull(this, "referenceNotNull");
		}
		assertTrue("Expected referenceNotNull to pass the null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DateNullTest.testObjectNullFailNoMessage: Date 'referenceNull'(null) is null.*

*DateNullTest.testObjectNullFailMessage: Date 'referenceNull'(null) is null. Extra info goes here.*