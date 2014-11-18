[BooleanNotSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/booleans/BooleanNotSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testBooleanNotSameFailNoMessage() {
		Boolean referenceA = null;
		Boolean referenceB = new Boolean(true);
		try
		{
			if(checker.isBooleanNotSame(this, referenceA, referenceB))
			{
				failer.failBooleanNotSame(this, "referenceA", "referenceB");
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
	public void testBooleanNotSameFailMessage() {
		Boolean referenceA = new Boolean(false);
		Boolean referenceB = new Boolean(false);
		try
		{
			if(checker.isBooleanNotSame(this, referenceA, referenceB))
			{
				failer.failBooleanNotSame(this, "referenceA", "referenceB", "Extra info goes here");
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
	public void testBooleanNotSameNoFail() {
		Boolean referenceA = Boolean.TRUE;
		Boolean referenceB = Boolean.TRUE; // these get same reference because of hashcode of "a"
		if(checker.isBooleanNotSame(this, referenceA, referenceB))
		{
			failer.failBooleanNotSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*BooleanNotSameTest.testBooleanNotSameFailMessage: Boolean 'referenceA'(false) is NOT same as Boolean 'referenceB'(false). Extra info goes here.*

*BooleanNotSameTest.testBooleanNotSameFailNoMessage: Boolean 'referenceA'(null) is NOT same as Boolean 'referenceB'(true).*

