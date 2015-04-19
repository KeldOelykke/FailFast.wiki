[ShortNotSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/shorts/ShortNotSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotSameFailNoMessage() {
		Short referenceA = null;
		Short referenceB = new Short((short)1);
		try
		{
			if(checker.isShortNotSame(this, referenceA, referenceB))
			{
				failer.failShortNotSame(this, "referenceA", "referenceB");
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
		Short referenceA = new Short((short)0);
		Short referenceB = new Short((short)0);
		try
		{
			if(checker.isShortNotSame(this, referenceA, referenceB))
			{
				failer.failShortNotSame(this, "referenceA", "referenceB", "Extra info goes here");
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
		Short referenceA = Short.MAX_VALUE;
		Short referenceB = referenceA;
		if(checker.isShortNotSame(this, referenceA, referenceB))
		{
			failer.failShortNotSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ShortNotSameTest.testObjectNotSameFailMessage: Short 'referenceA'(0) is NOT same as Short 'referenceB'(0). Extra info goes here.*

*ShortNotSameTest.testObjectNotSameFailNoMessage: Short 'referenceA'(null) is NOT same as Short 'referenceB'(1).*