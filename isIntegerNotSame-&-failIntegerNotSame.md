[IntegerNotSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/integers/IntegerNotSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotSameFailNoMessage() {
		Integer referenceA = null;
		Integer referenceB = new Integer(1);
		try
		{
			if(checker.isIntegerNotSame(this, referenceA, referenceB))
			{
				failer.failIntegerNotSame(this, "referenceA", "referenceB");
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
		Integer referenceA = new Integer(0);
		Integer referenceB = new Integer(0);
		try
		{
			if(checker.isIntegerNotSame(this, referenceA, referenceB))
			{
				failer.failIntegerNotSame(this, "referenceA", "referenceB", "Extra info goes here");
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
		Integer referenceA = Integer.MAX_VALUE;
		Integer referenceB = referenceA;
		if(checker.isIntegerNotSame(this, referenceA, referenceB))
		{
			failer.failIntegerNotSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*IntegerNotSameTest.testObjectNotSameFailMessage: Integer 'referenceA'(0) is NOT same as Integer 'referenceB'(0). Extra info goes here.*

*IntegerNotSameTest.testObjectNotSameFailNoMessage: Integer 'referenceA'(null) is NOT same as Integer 'referenceB'(1).*