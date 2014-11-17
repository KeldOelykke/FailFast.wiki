[ObjectSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/ObjectSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectSameFailNoMessage() {
		Object referenceA = null;
		Object referenceB = null;
		try
		{
			if(checker.isObjectSame(this, referenceA, referenceB))
			{
				failer.failObjectSame(this, "referenceA", "referenceB");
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
		Object referenceA = new Object();
		Object referenceB = referenceA;
		try
		{
			if(checker.isObjectSame(this, referenceA, referenceB))
			{
				failer.failObjectSame(this, "referenceA", "referenceB", "Extra info goes here");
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
		Object referenceA = new Integer(1);
		Object referenceB = new Integer(1); // A & B not same reference, but they are equals 
		if(checker.isObjectSame(this, referenceA, referenceB))
		{
			failer.failObjectSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ObjectSameTest.testObjectSameFailNoMessage: Object 'referenceA'(null) is same as object 'referenceB'(null).*

*ObjectSameTest.testObjectSameFailMessage: Object 'referenceA'(java.lang.Object@1c7d7100) is same as object 'referenceB'(java.lang.Object@1c7d7100). Extra info goes here.*
