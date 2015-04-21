[DateNotNullTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/dates/DateNotNullTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotNullFailNoMessage() {
		Date referenceNotNull = new Date();
		try
		{
			if(checker.isDateNotNull(this, referenceNotNull))
			{
				failer.failDateNotNull(this, "referenceNotNull");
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
	public void testObjectNotNullFailMessage() {
		Date referenceNotNull = new Date();
		try
		{
			if(checker.isDateNotNull(this, referenceNotNull))
			{
				failer.failDateNotNull(this, "referenceNotNull", "Extra info goes here");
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
	public void testObjectNullNoFail() {
		Date referenceNull = null;
		if(checker.isDateNotNull(this, referenceNull))
		{
			failer.failDateNotNull(this, "referenceNull");
		}
		assertTrue("Expected referenceNull to pass the not-null check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DateNotNullTest.testObjectNotNullFailNoMessage: Date 'referenceNotNull'(Tue Apr 21 18:25:01 CEST 2015) is NOT null.*

*DateNotNullTest.testObjectNotNullFailMessage: Date 'referenceNotNull'(Tue Apr 21 18:25:01 CEST 2015) is NOT null. Extra info goes here.*