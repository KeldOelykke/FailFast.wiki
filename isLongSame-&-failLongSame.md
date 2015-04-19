[LongSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/longs/LongSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectSameFailNoMessage() {
		Long referenceA = null;
		Long referenceB = null;
		try
		{
			if(checker.isLongSame(this, referenceA, referenceB))
			{
				failer.failLongSame(this, "referenceA", "referenceB");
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
		Long referenceA = new Long(1);
		Long referenceB = referenceA;
		try
		{
			if(checker.isLongSame(this, referenceA, referenceB))
			{
				failer.failLongSame(this, "referenceA", "referenceB", "Extra info goes here");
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
		Long referenceA = new Long(1);
		Long referenceB = new Long(1); // A & B not same reference, but they are equals 
		if(checker.isLongSame(this, referenceA, referenceB))
		{
			failer.failLongSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*LongSameTest.testObjectSameFailNoMessage: Long 'referenceA'(null) is same as Long 'referenceB'(null).*

*LongSameTest.testObjectSameFailMessage: Long 'referenceA'(1) is same as Long 'referenceB'(1). Extra info goes here.*