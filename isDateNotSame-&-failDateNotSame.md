[DateNotSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/dates/DateNotSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotSameFailNoMessage() {
		Date referenceA = null;
		Date referenceB = new Date(1000);
		try
		{
			if(checker.isDateNotSame(this, referenceA, referenceB))
			{
				failer.failDateNotSame(this, "referenceA", "referenceB");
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
	public void testObjectNotSameFailMessage() {
		Date referenceA = new Date(0);
		Date referenceB = new Date(0);
		try
		{
			if(checker.isDateNotSame(this, referenceA, referenceB))
			{
				failer.failDateNotSame(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testObjectNotSameNoFail() {
		Date referenceA = new Date(Long.MAX_VALUE);
		Date referenceB = referenceA;
		if(checker.isDateNotSame(this, referenceA, referenceB))
		{
			failer.failDateNotSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DateSameTest.testObjectSameFailNoMessage: Date 'referenceA'(null) is same as Date 'referenceB'(null).*

*DateSameTest.testObjectSameFailMessage: Date 'referenceA'(Thu Jan 01 01:00:01 CET 1970) is same as Date 'referenceB'(Thu Jan 01 01:00:01 CET 1970). Extra info goes here.*