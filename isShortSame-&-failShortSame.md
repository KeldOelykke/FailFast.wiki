[ShortSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/shorts/ShortSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectSameFailNoMessage() {
		Short referenceA = null;
		Short referenceB = null;
		try
		{
			if(checker.isShortSame(this, referenceA, referenceB))
			{
				failer.failShortSame(this, "referenceA", "referenceB");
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
		Short referenceA = new Short((short)1);
		Short referenceB = referenceA;
		try
		{
			if(checker.isShortSame(this, referenceA, referenceB))
			{
				failer.failShortSame(this, "referenceA", "referenceB", "Extra info goes here");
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
		Short referenceA = new Short((short)1);
		Short referenceB = new Short((short)1); // A & B not same reference, but they are equals 
		if(checker.isShortSame(this, referenceA, referenceB))
		{
			failer.failShortSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ShortSameTest.testObjectSameFailNoMessage: Short 'referenceA'(null) is same as Short 'referenceB'(null).*

*ShortSameTest.testObjectSameFailMessage: Short 'referenceA'(1) is same as Short 'referenceB'(1). Extra info goes here.*