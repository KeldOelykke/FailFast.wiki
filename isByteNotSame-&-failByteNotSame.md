[ByteNotSameTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/bytes/ByteNotSameTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testObjectNotSameFailNoMessage() {
		Byte referenceA = null;
		Byte referenceB = new Byte((byte)1);
		try
		{
			if(checker.isByteNotSame(this, referenceA, referenceB))
			{
				failer.failByteNotSame(this, "referenceA", "referenceB");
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
		Byte referenceA = new Byte((byte)0);
		Byte referenceB = new Byte((byte)0);
		try
		{
			if(checker.isByteNotSame(this, referenceA, referenceB))
			{
				failer.failByteNotSame(this, "referenceA", "referenceB", "Extra info goes here");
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
		Byte referenceA = Byte.MAX_VALUE;
		Byte referenceB = referenceA;
		if(checker.isByteNotSame(this, referenceA, referenceB))
		{
			failer.failByteNotSame(this, "referenceA", "referenceB");
		}
		assertTrue("Expected referenceA & referenceB to pass the not-same check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*ByteNotSameTest.testObjectNotSameFailMessage: Byte 'referenceA'(0) is NOT same as Byte 'referenceB'(0). Extra info goes here.*

*ByteNotSameTest.testObjectNotSameFailNoMessage: Byte 'referenceA'(null) is NOT same as Byte 'referenceB'(1).*