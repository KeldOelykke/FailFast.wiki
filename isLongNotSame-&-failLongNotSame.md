[LongNotSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/longs/LongNotSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotSameFailNoMessage() {
		Long referenceA = null;
		Long referenceB = new Long(1);
		try
		{
			if(checker.isLongNotSame(this, referenceA, referenceB))
			{
				failer.failLongNotSame(this, "referenceA", "referenceB");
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
		Long referenceA = new Long(0);
		Long referenceB = new Long(0);
		try
		{
			if(checker.isLongNotSame(this, referenceA, referenceB))
			{
				failer.failLongNotSame(this, "referenceA", "referenceB", "Extra info goes here");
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
		Long referenceA = Long.MAX_VALUE;
		Long referenceB = referenceA;
		if(checker.isLongNotSame(this, referenceA, referenceB))
		{
			failer.failLongNotSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*LongNotSameTest.testObjectNotSameFailMessage: Long 'referenceA'(0) is NOT same as Long 'referenceB'(0). Extra info goes here.*

*LongNotSameTest.testObjectNotSameFailNoMessage: Long 'referenceA'(null) is NOT same as Long 'referenceB'(1).*