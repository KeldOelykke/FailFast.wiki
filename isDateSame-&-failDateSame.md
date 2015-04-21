[DateSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/dates/DateSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectSameFailNoMessage() {
		Date referenceA = null;
		Date referenceB = null;
		try
		{
			if(checker.isDateSame(this, referenceA, referenceB))
			{
				failer.failDateSame(this, "referenceA", "referenceB");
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
	public void testObjectSameFailMessage() {
		Date referenceA = new Date(1000);
		Date referenceB = referenceA;
		try
		{
			if(checker.isDateSame(this, referenceA, referenceB))
			{
				failer.failDateSame(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testObjectSameNoFail() {
		Date referenceA = new Date(1000);
		Date referenceB = new Date(1000); // A & B not same reference, but they are equals 
		if(checker.isDateSame(this, referenceA, referenceB))
		{
			failer.failDateSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DateSameTest.testObjectSameFailNoMessage: Date 'referenceA'(null) is same as Date 'referenceB'(null).*

*DateSameTest.testObjectSameFailMessage: Date 'referenceA'(Thu Jan 01 01:00:01 CET 1970) is same as Date 'referenceB'(Thu Jan 01 01:00:01 CET 1970). Extra info goes here.*