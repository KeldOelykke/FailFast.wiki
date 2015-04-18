[DoubleNotSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/doubles/DoubleNotSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotSameFailNoMessage() {
		Double referenceA = null;
		Double referenceB = new Double(1d);
		try
		{
			if(checker.isDoubleNotSame(this, referenceA, referenceB))
			{
				failer.failDoubleNotSame(this, "referenceA", "referenceB");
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
		Double referenceA = new Double(0d);
		Double referenceB = new Double(0d);
		try
		{
			if(checker.isDoubleNotSame(this, referenceA, referenceB))
			{
				failer.failDoubleNotSame(this, "referenceA", "referenceB", "Extra info goes here");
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
		Double referenceA = Double.MAX_VALUE;
		Double referenceB = referenceA;
		if(checker.isDoubleNotSame(this, referenceA, referenceB))
		{
			failer.failDoubleNotSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DoubleNotSameTest.testObjectNotSameFailMessage: Double 'referenceA'(0.0) is NOT same as Double 'referenceB'(0.0). Extra info goes here.*

*DoubleNotSameTest.testObjectNotSameFailNoMessage: Double 'referenceA'(null) is NOT same as Double 'referenceB'(1.0).*
